# Diagnóstico

<!-- Preencha cada seção abaixo. Não renomeie nem remova os títulos: a correção é automática
     e procura exatamente estes títulos. Comentários como este são ignorados. -->

## Agente e modelo
<!-- Qual agente de código e qual modelo você usou. -->
Claude Code (extensão do VS Code), com o modelo Claude Opus 5.5 (`claude-opus-5-5`).

## Trecho do log entregue ao agente
<!-- Cole o trecho do log do GitHub Actions que você passou para o agente. -->
```
platform linux -- Python 3.12.16, pytest-9.2.0, pluggy-1.7.0
collected 7 items

tests/test_descontos.py ....                                             [ 57%]
tests/test_relatorio.py .F.                                              [100%]

=================================== FAILURES ===================================
________________ test_pedido_feito_a_noite_conta_no_dia_da_loja ________________

    def test_pedido_feito_a_noite_conta_no_dia_da_loja():
        # Pedido feito às 22h30 do dia 1º de março no horário da loja.
        pedidos = [{"criado_em": instante(2026, 3, 2, 1, 30), "valor_centavos": 4990}]
>       assert vendas_por_dia(pedidos) == {"2026-03-01": 4990}
E       AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}

tests/test_relatorio.py:22: AssertionError
=========================== short test summary info ============================
FAILED tests/test_relatorio.py::test_pedido_feito_a_noite_conta_no_dia_da_loja - AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}
========================= 1 failed, 6 passed in 0.04s ==========================
Error: Process completed with exit code 1.
```

## Causa apontada pelo agente
<!-- Com suas palavras: qual foi a causa que o agente apontou para a falha. -->
A função `data_do_pedido` em `loja/relatorio.py` usava `datetime.fromtimestamp(criado_em)` sem
informar fuso horário. Assim, o Python converte o instante para o fuso da máquina onde o código
está rodando. No meu Mac (UTC-3) o pedido de 02/03 01:30 UTC virava 01/03 22:30 e caía no dia
certo; no runner do GitHub, que roda em UTC, continuava 02/03 e o pedido ia para o dia errado.
O teste passava localmente só por coincidência de o meu computador estar no mesmo fuso da loja.

## A causa estava certa?
<!-- Sim ou não, e como você verificou. -->
Sim. Antes de mudar qualquer código, o agente reproduziu a falha localmente forçando outro fuso:
`TZ=UTC pytest` falhou no mesmo teste e com o mesmo erro do CI, e `TZ=America/Recife pytest`
passou. Depois da correção, rodei a suíte em vários fusos (UTC, America/Recife, Asia/Tokyo,
America/Los_Angeles, Pacific/Kiritimati) e os 7 testes passaram em todos. O run seguinte no
GitHub Actions ficou verde nos três jobs.

## Correção aplicada
<!-- O que foi alterado. Se o agente sugeriu alguma correção que você recusou, conte aqui. -->
- `loja/relatorio.py`: criada a constante `FUSO_DA_LOJA = ZoneInfo("America/Recife")` (fuso de
  Campina Grande - PB) e o cálculo passou a ser `datetime.fromtimestamp(criado_em, tz=FUSO_DA_LOJA)`.
  Assim o dia do pedido segue sempre o calendário da loja, como diz o README, não o da máquina.
- `requirements.txt`: adicionado `tzdata`, para o `zoneinfo` funcionar também em sistemas que
  não têm a base de fusos horários instalada (por exemplo, Windows).

A primeira proposta do agente já foi a correção aplicada; não precisei recusar nenhuma. O
próprio agente apontou e descartou a alternativa de definir `TZ` no workflow ou `ENV TZ` no
Dockerfile: o CI ficaria verde, mas o bug continuaria em qualquer máquina com outro fuso, e
mudar o ambiente não conta como correção segundo o enunciado.
