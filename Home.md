Convocatoria(ID_Partido,ID_Equipo,ID_Jugador), clave(ID_Partido,ID_Equipo,ID_Jugador).
Equipo(ID_Equipo,Nombre,.ID_Jugador)
Liga_Equipo(ID_Liga,ID_Equipo),clave(ID_Liga,ID_Equipo).
Eventos(ID_Evento,ID_Equipo,Fecha),clave(ID_Evento).
Partido(ID_Partido,Torneo,Local,Visitante,Fecha,Resultado),clave(ID_Partido)
Gol(ID_Jugador,ID_Partido,Marcador) clave(ID_Partido,Marcador)
Goleadores(ID_Torneo,ID_Jugador,Goles).
Clasificacion(ID_Liga,ID_Equipo,Jornadas,Ganados,Empatados,Perdidos,RecGoles,RecAsist) clave(ID_Liga,ID_Equipo).
Jugador(ID_Jugador,Nombre,Contraseña,Telefono,Valoración,Posición,Dorsal,Goles,Asistencias,Partidos,Foto),clave(ID_Jugador).
