# PPPoE, VLAN, DNS e DHCP

## PPPoE

PPPoE é um protocolo usado por muitos provedores para autenticar clientes na rede.

Problemas comuns:
- Usuário ou senha incorretos.
- Cliente bloqueado por contrato ou financeiro.
- Falha de autenticação no concentrador.
- Roteador mal configurado.

## VLAN

VLAN separa redes logicamente dentro da mesma infraestrutura física.

Usos comuns:
- Separação de clientes.
- Segmentação de serviços.
- Organização da rede.
- Transporte de tráfego específico.

## DNS

DNS traduz nomes de sites para endereços IP.

Sintomas de problema de DNS:
- Internet conecta, mas sites não abrem.
- Alguns sites abrem e outros não.
- Ping por IP funciona, mas por nome falha.

## DHCP

DHCP entrega configurações automáticas de rede.

Sintomas de problema de DHCP:
- Dispositivo recebe IP automático inválido.
- Sem gateway.
- Sem DNS.
- Conflito de IP.

## Diagnóstico rápido

```bash
ipconfig /all
ipconfig /release
ipconfig /renew
ipconfig /flushdns
nslookup google.com
ping 8.8.8.8
```
