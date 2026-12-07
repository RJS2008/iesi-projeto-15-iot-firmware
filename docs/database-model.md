# Modelo Relacional
 
## Utilizador
PK: idUtilizador
 
## TipoDispositivo
PK: idTipo
 
## Localizacao
PK: idLocalizacao
 
## Firmware
PK: idFirmware
 
## Dispositivo
PK: idDispositivo
FK: idTipo
FK: idLocalizacao
 
## AtualizacaoFirmware
PK: idAtualizacao
FK: idDispositivo
FK: idFirmware
FK: idUtilizador
