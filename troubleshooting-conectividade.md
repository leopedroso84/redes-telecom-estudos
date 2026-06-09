# Troubleshooting de Conectividade

Este procedimento ajuda a investigar problemas comuns de conexão com a internet ou rede local.

## 1. Identificar o escopo do problema

Perguntas iniciais:
- Afeta apenas um dispositivo ou todos?
- O problema ocorre via cabo, Wi-Fi ou ambos?
- A conexão caiu totalmente ou está lenta?
- O problema começou após alguma alteração?
- Há energia nos equipamentos?

## 2. Verificações físicas

- Conferir se o roteador está ligado.
- Verificar cabos de energia e rede.
- Conferir LEDs da ONU, roteador ou switch.
- Verificar se há cabo rompido, mal encaixado ou porta com mau contato.

## 3. Verificações no dispositivo

- Conferir se o Wi-Fi está ativado.
- Testar outro navegador.
- Reiniciar computador ou celular.
- Esquecer e reconectar à rede Wi-Fi.
- Testar outro dispositivo na mesma rede.

## 4. Testes de rede

Comandos úteis:

```bash
ipconfig
ping 8.8.8.8
ping google.com
tracert google.com
nslookup google.com
```

## 5. Interpretação básica

### Ping para 8.8.8.8 responde, mas sites não abrem
Possível problema de DNS.

### Ping para gateway não responde
Possível problema local, Wi-Fi, cabo, IP ou roteador.

### Ping para gateway responde, mas internet não
Possível problema na WAN, provedor, PPPoE, ONU ou rota externa.

### Apenas um dispositivo apresenta problema
Possível configuração local, driver, Wi-Fi, IP, DNS ou sistema operacional.

## 6. Ações comuns

- Renovar IP.
- Limpar cache DNS.
- Reiniciar roteador/ONU, quando autorizado.
- Trocar DNS.
- Testar cabo de rede.
- Testar conexão direta.
- Verificar autenticação PPPoE.
- Escalonar para equipe de campo ou N2 quando necessário.
