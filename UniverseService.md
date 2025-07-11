# UniverseService Wiki

## Descripción General

UniverseService es un módulo de Roblox (Luau) que gestiona mundos virtuales y datos de jugadores a través de DataStores. Permite crear, administrar y teleportar jugadores entre diferentes mundos dentro del universo del juego.

## Dependencias

- `DataStoreService`: Para persistencia de datos
- `Players`: Gestión de jugadores
- `ReplicatedStorage`: Almacenamiento replicado
- `TeleportService`: Teletransporte entre servidores
- `UserInputService`: Entrada de usuario
- `Pulsar`: Librería externa para utilidades

## Tipos de Datos

### UniversalPlayerData

```lua
export type UniversalPlayerData = {
    PlayingWorld: string | "None",
    PlayableWorlds: {string}
}
```

Representa los datos de un jugador en el universo:
- `PlayingWorld`: ID del mundo actual donde está jugando (o "None")
- `PlayableWorlds`: Lista de mundos a los que tiene acceso

### UniversalWorldData

```lua
export type UniversalWorldData = {
    WorldId: string,
    PlayersPlaying: {number},
    PlayersWithPerms: {number},
    Owner: number,
    AccessCode: string,
    WorldTitle: string,
}
```

Representa los datos de un mundo:
- `WorldId`: Identificador único del mundo
- `PlayersPlaying`: Lista de IDs de jugadores actualmente jugando
- `PlayersWithPerms`: Lista de IDs de jugadores con permisos
- `Owner`: ID del propietario del mundo
- `AccessCode`: Código de acceso para el servidor reservado
- `WorldTitle`: Título del mundo

## Funciones Principales

### Gestión de Mundos Activos

#### `US.SetPlayingWorld(userId: number)`
Establece el mundo en el que está jugando actualmente el usuario.
- Obtiene el WorldId del ReplicatedStorage
- Actualiza la lista de jugadores del mundo
- Actualiza el estado del jugador

#### `US.ClearPlayingWorld(userId: number)`
Limpia el estado de juego del jugador, estableciéndolo en "None".
- Remueve al jugador de la lista de jugadores activos del mundo
- Establece PlayingWorld como "None"

#### `US.GetPlayerWorldId(userId: number) -> string`
Obtiene el ID del mundo en el que está jugando el usuario.
- Retorna el WorldId actual o "None" si no está jugando

### Gestión de Permisos

#### `US.SetPerms(userId: number, worldId: string)`
Para mayor seguridad y optimizacion es recomendable usar SetPermsBulkAsync()
Otorga permisos a un usuario para acceder a un mundo específico.
- Añade al usuario a la lista de permisos del mundo
- Añade el mundo a la lista de mundos jugables del usuario

#### `US.SetPermsBulkAsync(players: {number}, worldId: string)`
Otorga permisos en lote a múltiples jugadores para un mundo.
- Optimizado para reducir llamadas al DataStore
- Evita duplicados en las listas de permisos

#### `US.RemovePerms(userId: number, worldId: string)`
Remueve los permisos de un usuario para un mundo específico.
- Elimina al usuario de la lista de permisos del mundo
- Elimina el mundo de la lista de mundos jugables del usuario

#### `US.PlayerHasPermsOverWorld(worldId: string, userId: number) -> boolean`
Verifica si un jugador tiene permisos sobre un mundo específico.
- Retorna `true` si el jugador tiene permisos, `false` en caso contrario

### Gestión de Mundos

#### `US.CreateWorld(userId: number, data: UniversalWorldData) -> string`
Crea un nuevo mundo y retorna su ID.
- Genera un UUID único para el mundo
- Establece al usuario como propietario
- Otorga permisos automáticamente al creador
- Retorna el WorldId generado

#### `US.NewWorldData(data: UniversalWorldData) -> UniversalWorldData`
Crea una nueva estructura de datos de mundo con valores por defecto.
- Asegura que todos los campos requeridos estén presentes
- Proporciona valores por defecto para campos faltantes

#### `US.GetWorldsWithPerms(userId: number) -> {string}`
Obtiene la lista de mundos a los que el usuario tiene acceso.
- Retorna un array con los IDs de los mundos jugables

### Teletransporte

#### `US.TeleportToWorld(worldId: string, Player: Player)`
Teletransporta a un jugador a un mundo específico.
- Verifica que el jugador tenga permisos
- Gestiona códigos de acceso de servidor reservado
- Configura datos de teletransporte
- Ejecuta el teletransporte usando TeleportService

**Proceso de Teletransporte:**
1. Verifica permisos del jugador
2. Obtiene o crea un código de acceso del servidor
3. Prepara datos de teletransporte (WorldId, FirstTimeRunning)
4. Configura TeleportOptions con el código de acceso
5. Ejecuta el teletransporte

## Funciones Auxiliares Internas

### Funciones de DataStore Seguras

#### `safeGetAsync(key: number) -> UniversalPlayerData?`
Lectura segura de datos de jugador con manejo de errores.

#### `safeUpdateAsync(key: number, updateFn: function)`
Actualización segura de datos de jugador con manejo de errores.

#### `safeGetWorldAsync(key: number) -> UniversalWorldData?`
Lectura segura de datos de mundo con manejo de errores.

#### `safeUpdateWorldAsync(key: number, updateFn: function)`
Actualización segura de datos de mundo con manejo de errores.

### Alias de Funciones

- `US.SUWA`: Alias para `safeUpdateWorldAsync`
- `US.SGWA`: Alias para `safeGetWorldAsync`
- `US.SUA`: Alias para `safeUpdateAsync`
- `US.SGA`: Alias para `safeGetAsync`

## Configuración

### Constantes

- `PlaceId`: ID del lugar de destino para teletransporte (124416075195369)
- `UniverseGlobalDatastore`: DataStore global para datos de jugadores
- `WorldUniverseGlobalDatastore`: DataStore global para datos de mundos

### Datos por Defecto

```lua
local UniversalPlayerDataDefault = {
    PlayingWorld = "None",
    PlayableWorlds = {}
}
```

## Uso Típico

### Crear un Mundo
```lua
local US = require(path.to.UniverseService)
local newWorldId = US.CreateWorld(player.UserId, {
    WorldTitle = "Mi Mundo Genial",
    -- otros datos opcionales
})
```

### Dar Permisos a Jugadores
```lua
-- Permiso individual
US.SetPerms(targetUserId, worldId)

-- Permisos en lote
US.SetPermsBulkAsync({userId1, userId2, userId3}, worldId)
```

### Teletransportar a un Mundo
```lua
US.TeleportToWorld(worldId, player)
```

### Verificar Permisos
```lua
if US.PlayerHasPermsOverWorld(worldId, player.UserId) then
    -- El jugador tiene permisos
    US.TeleportToWorld(worldId, player)
end
```

## Consideraciones Importantes

1. **Límites de DataStore**: El módulo está optimizado para respetar los límites de DataStore de Roblox
2. **Manejo de Errores**: Todas las operaciones de DataStore incluyen manejo de errores con `pcall`
3. **Duplicados**: Las funciones previenen la inserción de datos duplicados
4. **Servidores Reservados**: Gestiona automáticamente códigos de acceso para servidores reservados
5. **Dependencias**: Requiere el módulo Pulsar para funcionalidades auxiliares

## Notas de Implementación

- Utiliza `UpdateAsync` en lugar de `GetAsync`/`SetAsync` para operaciones atómicas
- Implementa valores por defecto para garantizar consistencia de datos
- Incluye logging para debugging y monitoreo
- Optimizado para operaciones en lote para reducir llamadas al DataStore