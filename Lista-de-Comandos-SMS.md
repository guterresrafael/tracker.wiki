# Lista de Comandos SMS (TK103B)

1. Configuração Dispositivo
---------------------------

### Inicializar Dispositivo
```
begin123456
begin ok!
```

### Alterar Senha (deve ser 6 numeros)
```
password123456 888888
password ok!
```

### Autorização Telefone Admin
```
admin123456 5384840101
admin ok!

noadmin123456 5384840101
noadmin ok
```

### Reinicializar Configuração
```
reset123456
reset ok
```

### Configurar TimeZone
```
time zone123456 -3
time ok
```

2. Configuração Rastreamento
---------------------------------------

### Rastreamento
```
fix030s005n123456
```

### Rastreamento Contínuo
```
fix030s***n123456
<sem resposta>

nofix123456
```

3. Localização
------------------

### Localização Simples
```
Ligar para o aparelho de um número autorizado
Mensagem SMS com os dados de localização
```

### Consultar IMEI
```
imei123456
999999999999999
```

### Configurar TCP/UDP
Modo UDP
```
gprs123456,1,1
```
Modo TCP
```
gprs123456,0,0
```

### Configurar Servidor GPRS
```
apn123456 gprs.oi.com.br
APN ok

up123456 oi oi
user,password ok!
```

### Configurar Servidor Rastreamento
```
adminip123456 200.199.198.197 5001
adminip ok
```

### Configurar Modo de Rastreamento
```
sms123456
SMS ok!

gprs123456
GPRS ok!
```

### Ativar Indicador de Combustível GPRS
```
protocol123456 18

protocol123456 12
```
