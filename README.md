# Mi Privada · Prototipo de administración residencial

Prototipo funcional en **un solo archivo `index.html`** (HTML + CSS + JavaScript puro). Viene con datos de ejemplo de una privada de 40 casas ("Privada Los Encinos") guardados en `localStorage`.

**Cuentas demo:** usa los botones de la pantalla de inicio (Administradora de plataforma, Presidente, Tesorera, Vecina, Comité) o entra con cualquier correo de ejemplo, por ejemplo `ana.lopez@ejemplo.mx`, y la contraseña `demo123`.

**Cómo funcionan las cuentas:**
- **Una cuenta por casa.** En “Registrar mi casa” el vecino elige su calle y ve solo los números de casa que existen y que aún no tienen cuenta. Son obligatorios el nombre del titular y un teléfono de 10 dígitos.
- **Autorización.** La solicitud queda *por autorizar* hasta que el Presidente o la Administradora de plataforma confirmen que esa persona vive ahí. Mientras tanto no puede entrar.
- **Acceso familiar.** La cuenta de cada casa se comparte con la familia: pueden estar conectados hasta 4 dispositivos al mismo tiempo (el límite se ajusta en el Panel). Desde *Mi perfil* se ven y se desconectan los dispositivos.
- **Calles y números** se configuran en *Panel de administración → Calles y casas*.

> ⚠️ Mientras sea prototipo, cada navegador tiene **sus propios datos**: lo que hace un vecino en su celular no lo ve el presidente en su laptop. Para compartir datos de verdad, sigue la parte 2 de esta guía.

---

## 1. Publicarlo en GitHub Pages (gratis, unos 5 minutos)

1. Entra a <https://github.com> y crea una cuenta (o inicia sesión).
2. Haz clic en **New repository**. Ponle un nombre, por ejemplo `mi-privada`, déjalo como **Public** y pulsa **Create repository**.
3. En el repositorio, entra a **Add file → Upload files**, arrastra `index.html` (y este `README.md` si quieres) y pulsa **Commit changes**.
4. Ve a **Settings → Pages**. En *Build and deployment* elige **Source: Deploy from a branch**, **Branch: `main`** y la carpeta **`/ (root)`**. Pulsa **Save**.
5. Espera 1 o 2 minutos y recarga la página: aparecerá la liga, del tipo `https://TU-USUARIO.github.io/mi-privada/`.
6. **Para instalarla como app:**
   - **iPhone/iPad:** abre la liga en Safari → Compartir → *Agregar a pantalla de inicio*.
   - **Android:** abre la liga en Chrome → menú ⋮ → *Instalar app* o *Agregar a la pantalla principal*.

Para actualizar la app, sube de nuevo `index.html` con el mismo nombre (*Add file → Upload files*). GitHub reemplaza el archivo.

**Opcional (PWA completa y uso sin internet):** el prototipo genera su manifest dentro del mismo archivo. Si quieres que Chrome muestre siempre el botón "Instalar" y que la app abra sin conexión, agrega más adelante un `manifest.webmanifest`, íconos PNG y un `sw.js` (service worker) como archivos aparte.

**Dependencias externas:** ninguna. Funciona sin conexión una vez cargada.

**Pase de visita:** se generan en la app de vigilancia de la caseta. Configura su nombre, imagen y link en *Panel de administración → Privada*.

---

## 2. Convertirlo en una app real con Supabase (recomendado)

Supabase te da en un solo servicio una base de datos PostgreSQL compartida, inicio de sesión real (correo o teléfono), almacenamiento de fotos y PDF, y seguridad por renglón (RLS). El plan gratuito alcanza para una privada de 40 casas.

### Pasos recomendados

1. **Crea el proyecto** en <https://supabase.com>. Elige una región cercana (por ejemplo `us-east-1` o `us-west-1`).
2. **Crea las tablas:** abre *SQL Editor* y ejecuta el script del modelo de datos que viene abajo.
3. **Activa el inicio de sesión:** en *Authentication → Providers*, activa **Email** (enlace mágico o contraseña). Si quieres entrar con **teléfono**, actívalo y conecta un proveedor de SMS o WhatsApp (por ejemplo Twilio). El registro crea el perfil con `estado = 'pendiente'`; las políticas RLS no dejan ver datos hasta que el Presidente o la plataforma lo pasen a `activo`. Supabase permite varias sesiones simultáneas con la misma cuenta; el límite de dispositivos se controla con la tabla `sesiones`.
4. **Crea el almacenamiento:** en *Storage*, crea los buckets privados `comprobantes`, `reportes`, `actas` y `gastos`, y uno público llamado `publico` para noticias, fotos de terrazas y el logo.
5. **Conecta el front-end:** en `index.html` agrega `<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>` y crea el cliente con la *URL* y la *anon key* del proyecto. La *anon key* es pública; la seguridad la dan las políticas RLS.
6. **Reemplaza la capa de datos módulo por módulo.** El código ya está separado en módulos (`Store`, `Auth`, `Reservas`, `Reportes`, `Cuotas`, `Noticias`…):
   - `Auth.login` → `supabase.auth.signInWithPassword()` o `signInWithOtp()`.
   - `Store.save()` → `insert` / `update` en la tabla que corresponda.
   - `Media.process()` se queda igual (comprime la foto), pero en vez de guardar Base64 se sube el archivo con `supabase.storage.from('comprobantes').upload(...)` y en la tabla solo se guarda la ruta.
   - `Notif.push` → insertar en `notificaciones`; con **Realtime** los avisos llegan al instante.
7. **Mueve al servidor las reglas críticas** para que nadie las pueda saltar desde el navegador:
   - Que no haya traslapes de reservas: restricción `EXCLUDE` (incluida en el script).
   - Que los apartados expiren a las 24 h: tarea programada con `pg_cron` (incluida).
   - Que solo tesorería o presidencia validen: políticas RLS (incluidas).
8. **Importa los datos actuales:** en *Panel admin → Datos → Exportar respaldo JSON* descargas todo, y con un script de Node lo insertas en las tablas.
9. **Notificaciones fuera de la app** (opcional): Edge Functions + WhatsApp Business API o Web Push.
10. **Hospedaje:** puedes seguir en GitHub Pages; el front-end sigue siendo un archivo estático.

### Modelo de tablas (SQL para Supabase / PostgreSQL)

```sql
-- Extensiones
create extension if not exists btree_gist;
create extension if not exists pg_cron;

-- Tipos
create type rol_t       as enum ('plataforma','admin','tesorero','comite','vecino');
create type cuenta_estado as enum ('pendiente','activo','rechazado');
create type res_estado  as enum ('apartada','revision','confirmada','rechazada','expirada','cancelada','finalizada');
create type rep_estado  as enum ('recibido','revision','proceso','resuelto','cerrado','rechazado');
create type pago_estado as enum ('revision','validado','rechazado');

-- Configuración general (una sola fila)
create table config (
  id int primary key default 1 check (id = 1),
  nombre text not null, direccion text, logo_url text, periodo text,
  banco text, titular text, cuenta text, clabe char(18),
  cuota_monto numeric(10,2) not null default 1200, cuota_dia_limite int default 10,
  cuota_recargo numeric(10,2) default 150, desc_pronto_pago numeric(5,2) default 5,
  dia_pronto_pago int default 5, desc_anual numeric(5,2) default 10, inicio_cobro date,
  res_bloquear_morosos boolean default true, res_limite_mes int default 2,
  res_horas_apartado int default 24, res_horas_cancel int default 72, res_politica text,
  reglamento_fecha date, max_dispositivos int default 4,
  vigilancia_nombre text, vigilancia_link text, vigilancia_imagen_url text
);

-- Casas (una por número) y perfiles (vinculados a auth.users)
-- Catálogo de casas (lo que en el prototipo es "Calles y casas")
create table casas (
  id uuid primary key default gen_random_uuid(),
  calle text not null, numero int not null, activa boolean default true,
  unique (calle, numero)
);
create table perfiles (
  id uuid primary key references auth.users on delete cascade,
  casa_id uuid references casas, nombre text not null, apellidos text,
  telefono text, correo text, foto_url text, rol rol_t not null default 'vecino', cargo text,
  residentes int default 1, vehiculos text[] default '{}', mascotas text,
  emergencia_nombre text, emergencia_tel text, tel_visible boolean default false,
  acepto_reglamento_at timestamptz, activo boolean default true, created_at timestamptz default now(),
  estado cuenta_estado not null default 'pendiente', motivo_rechazo text,
  aprobado_por uuid references perfiles, aprobado_at timestamptz
);
-- Una sola cuenta por casa (pendiente o activa):
create unique index una_cuenta_por_casa on perfiles (casa_id) where estado in ('pendiente','activo') and activo;
-- Dispositivos conectados (sesiones compartidas por la familia)
create table sesiones (
  id uuid primary key default gen_random_uuid(), perfil_id uuid references perfiles on delete cascade,
  dispositivo text, created_at timestamptz default now(), ultimo_uso timestamptz default now()
);
-- Anuncios de vecinos: 7 días, uno activo por casa
create table anuncios (
  id uuid primary key default gen_random_uuid(), casa_id uuid references casas not null,
  usuario_id uuid references perfiles, titulo text not null check (length(titulo) <= 60),
  descripcion text not null check (length(descripcion) <= 220), categoria text, imagen_url text not null,
  created_at timestamptz default now(), expira_at timestamptz not null default now() + interval '7 days'
);

-- Terrazas y reservas
create table terrazas (
  id uuid primary key default gen_random_uuid(), nombre text not null, capacidad int,
  precio numeric(10,2), deposito numeric(10,2), hora_inicio time, hora_fin time,
  dur_min int, dur_max int, reglas text, fotos text[] default '{}', color text
);
create table reservas (
  id uuid primary key default gen_random_uuid(), folio text unique not null,
  terraza_id uuid references terrazas not null, usuario_id uuid references perfiles not null,
  fecha date not null, inicio time not null, fin time not null,
  invitados int, tipo_evento text, notas text, estado res_estado not null default 'apartada',
  monto numeric(10,2), deposito numeric(10,2), comprobante_url text, comprobante_at timestamptz,
  motivo_rechazo text, validada_por uuid references perfiles, validada_at timestamptz,
  reembolso numeric(10,2), vence_at timestamptz not null, created_at timestamptz default now(),
  -- Sin traslapes mientras la reserva esté activa:
  constraint sin_traslape exclude using gist (
    terraza_id with =,
    tsrange(fecha + inicio, fecha + fin) with &&
  ) where (estado in ('apartada','revision','confirmada'))
);
create table reserva_historial (
  id bigserial primary key, reserva_id uuid references reservas on delete cascade,
  estado res_estado, texto text, por uuid references perfiles, created_at timestamptz default now()
);
create table reserva_entregas (
  reserva_id uuid primary key references reservas on delete cascade,
  limpieza boolean, sin_danos boolean, mobiliario boolean, basura boolean,
  descuento numeric(10,2) default 0, devuelto numeric(10,2), observaciones text,
  registrado_por uuid references perfiles, created_at timestamptz default now()
);

-- Reportes / incidencias
create table reportes (
  id uuid primary key default gen_random_uuid(), folio text unique not null,
  usuario_id uuid references perfiles, categoria text not null, descripcion text not null,
  ubicacion text, prioridad text check (prioridad in ('baja','media','alta')),
  fotos text[] not null check (array_length(fotos,1) between 1 and 3),
  foto_despues text, estado rep_estado default 'recibido', publico boolean default true,
  asignado text, created_at timestamptz default now()
);
create table reporte_timeline (
  id bigserial primary key, reporte_id uuid references reportes on delete cascade,
  estado rep_estado, texto text, foto_url text, por uuid references perfiles, created_at timestamptz default now()
);
create table reporte_afectados (
  reporte_id uuid references reportes on delete cascade, usuario_id uuid references perfiles,
  primary key (reporte_id, usuario_id)
);

-- Cuotas
create table pagos (
  id uuid primary key default gen_random_uuid(), folio text unique not null,
  casa_id uuid references casas not null, usuario_id uuid references perfiles,
  meses date[] not null,               -- primer día de cada mes pagado
  monto numeric(10,2) not null, fecha date not null, metodo text, referencia text,
  comprobante_url text not null, estado pago_estado default 'revision', comentario text,
  validado_por uuid references perfiles, validado_at timestamptz, created_at timestamptz default now()
);

-- Comunicación y comunidad
create table noticias (
  id uuid primary key default gen_random_uuid(), titulo text not null, texto text not null,
  imagen_url text, categoria text, fijada boolean default false, urgente boolean default false,
  autor_id uuid references perfiles, created_at timestamptz default now()
);
create table noticia_lecturas (noticia_id uuid references noticias on delete cascade, usuario_id uuid references perfiles, created_at timestamptz default now(), primary key (noticia_id, usuario_id));
create table noticia_reacciones (noticia_id uuid references noticias on delete cascade, usuario_id uuid references perfiles, emoji text, primary key (noticia_id, usuario_id, emoji));
create table reglamento (id serial primary key, capitulo text, titulo text, orden int, articulos text[]);
create table encuestas (id uuid primary key default gen_random_uuid(), pregunta text, descripcion text, opciones text[], cierre date, estado text default 'abierta', autor_id uuid references perfiles, created_at timestamptz default now());
create table votos (encuesta_id uuid references encuestas on delete cascade, casa_id uuid references casas, opcion int, usuario_id uuid references perfiles, created_at timestamptz default now(), primary key (encuesta_id, casa_id)); -- un voto por casa
create table asambleas (id uuid primary key default gen_random_uuid(), titulo text, tipo text, fecha date, hora time, lugar text, estado text, orden_dia text[], acuerdos text[], acta_url text);
create table eventos (id uuid primary key default gen_random_uuid(), titulo text, fecha date, hora time, lugar text, descripcion text, emoji text);
create table evento_asistentes (evento_id uuid references eventos on delete cascade, usuario_id uuid references perfiles, primary key (evento_id, usuario_id));
create table sugerencias (id uuid primary key default gen_random_uuid(), usuario_id uuid references perfiles, anonimo boolean, categoria text, texto text, estado text default 'nueva', respuesta text, respondido_por uuid references perfiles, created_at timestamptz default now());
create table perdidos (id uuid primary key default gen_random_uuid(), tipo text check (tipo in ('perdido','encontrado')), titulo text, descripcion text, lugar text, foto_url text, usuario_id uuid references perfiles, resuelto boolean default false, created_at timestamptz default now());
create table telefonos (id uuid primary key default gen_random_uuid(), nombre text, tel text, categoria text, nota text);
create table gastos (id uuid primary key default gen_random_uuid(), fecha date, concepto text, categoria text, monto numeric(10,2), comprobante_url text, registrado_por uuid references perfiles, created_at timestamptz default now());
create table notificaciones (id uuid primary key default gen_random_uuid(), destino text not null, titulo text, texto text, link text, created_at timestamptz default now()); -- destino: uuid de usuario | 'all' | 'staff' | 'fin'
create table notificacion_lecturas (notificacion_id uuid references notificaciones on delete cascade, usuario_id uuid references perfiles, primary key (notificacion_id, usuario_id));
create table bitacora (id bigserial primary key, usuario_id uuid references perfiles, accion text, detalle text, created_at timestamptz default now());

-- Ayudantes de rol para las políticas
create or replace function mi_rol() returns rol_t language sql stable security definer as $$ select rol from perfiles where id = auth.uid() $$;
create or replace function es_fin() returns boolean language sql stable as $$ select mi_rol() in ('admin','tesorero') $$;
create or replace function es_mgr() returns boolean language sql stable as $$ select mi_rol() in ('admin','plataforma') $$;
create or replace function es_staff() returns boolean language sql stable as $$ select mi_rol() in ('admin','tesorero','comite') $$;

-- Seguridad por renglón (ejemplos clave; repetir el patrón en las demás tablas)
alter table reservas enable row level security;
-- Anuncios: validar con un trigger que la casa no tenga otro anuncio vigente antes de insertar
create policy res_ver      on reservas for select using (auth.uid() is not null);  -- el calendario muestra horarios ocupados
create policy res_crear    on reservas for insert with check (usuario_id = auth.uid() and estado = 'apartada');
create policy res_editar   on reservas for update using (usuario_id = auth.uid() or es_fin());

alter table pagos enable row level security;
create policy pago_ver     on pagos for select using (usuario_id = auth.uid() or es_fin());
create policy pago_crear   on pagos for insert with check (usuario_id = auth.uid() and estado = 'revision');
create policy pago_validar on pagos for update using (es_fin());

alter table reportes enable row level security;
create policy rep_ver      on reportes for select using (publico or usuario_id = auth.uid() or es_staff());
create policy rep_crear    on reportes for insert with check (usuario_id = auth.uid());
create policy rep_gestion  on reportes for update using (es_staff());

alter table perfiles enable row level security;
create policy perf_ver     on perfiles for select using (auth.uid() is not null); -- en la app, ocultar el teléfono si tel_visible = false (o crear una vista)
create policy perf_editar  on perfiles for update using (id = auth.uid() or es_mgr());  -- solo es_mgr() cambia estado/rol (validar con trigger)

-- Expiración automática de apartados (cada 5 minutos)
-- Anuncios: borrar los que ya cumplieron 7 días (cada hora)
select cron.schedule('limpiar-anuncios', '0 * * * *', $$ delete from anuncios where expira_at < now(); $$);

select cron.schedule('expirar-apartados', '*/5 * * * *', $$
  update reservas set estado = 'expirada'
  where estado = 'apartada' and vence_at < now();
$$);
```

**Storage:** las rutas recomendadas son `comprobantes/{usuario_id}/{reserva_o_pago_id}.jpg` y `reportes/{reporte_id}/{n}.jpg`. Agrega políticas para que cada vecino suba y lea solo su carpeta y para que `es_fin()` / `es_staff()` lean todo.

### ¿Y Firebase?

También funciona: **Firebase Auth** (correo o teléfono por SMS), **Firestore** (una colección por cada tabla de arriba, con `reserva_historial` y `reporte_timeline` como subcolecciones), **Storage** para las fotos y **Cloud Functions** con un programador para expirar apartados. La desventaja es que Firestore no tiene una restricción nativa contra traslapes: hay que validar dentro de una *transaction* o de una Cloud Function. Por eso, para reservas y cuotas, se recomienda Supabase.
