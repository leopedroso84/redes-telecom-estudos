# Conceitos Básicos de Redes

## IP

Endereço IP identifica um dispositivo dentro de uma rede. Pode ser privado, público, fixo ou dinâmico.

Exemplos de faixas privadas:
- 192.168.0.0/16
- 172.16.0.0/12
- 10.0.0.0/8

## Máscara de rede

Define o tamanho da rede e quais endereços pertencem ao mesmo segmento.

Exemplo comum:
- IP: 192.168.1.10
- Máscara: 255.255.255.0
- Rede: 192.168.1.0/24

## Gateway

É o endereço usado para sair da rede local e acessar outras redes, como a internet.

Geralmente é o endereço do roteador.

## DNS

DNS converte nomes de domínio em endereços IP.

Exemplo:
- google.com → endereço IP correspondente

Problemas de DNS podem causar falha para abrir sites mesmo quando há conexão ativa.

## DHCP

DHCP distribui automaticamente endereços IP, máscara, gateway e DNS para os dispositivos.

Quando há falha no DHCP, o dispositivo pode ficar sem IP válido ou assumir endereço automático.

## LAN e WAN

LAN é a rede local.
WAN é a rede externa ou conexão com a operadora/provedor.

## Wi-Fi

Rede sem fio que utiliza ondas de rádio. Pode operar principalmente em 2.4 GHz e 5 GHz.

2.4 GHz:
- Maior alcance.
- Mais interferência.
- Menor velocidade.

5 GHz:
- Menor alcance.
- Menos interferência.
- Maior velocidade.
