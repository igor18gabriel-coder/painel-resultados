# Painel de Resultados — Universidade Fastfood Milionário

Painel de vendas, faturamento e metas por squad. Dados no Supabase (projeto painel-eventos).

## Mesa do Rei (`mesa-do-rei/`)

Na TV, abrir `rei/` (atalho para `mesa-do-rei/#tv`, o modo TV). Painel de TV com a classificação de SDRs e closers. Reuniões vêm do Clint (`reu_reunioes`) e vendas do Conta Azul, com a mesma regra e as mesmas senhas do Painel de Resultados.
Cálculos nas funções `mr_*` do Supabase; equipe em `mr_pessoas`, percentuais e mês inicial em `mr_config`, acertos manuais em `mr_vendas`.

## Calculador de CMV e CMO (`cmv/`)

Cada cliente entra com o nome dele e a senha de cliente; o que preenche fica salvo no Supabase. O administrador entra com a senha ADM e vê todos os clientes (somente leitura) e a evolução por dia.
Tabelas e funções `cmv_*` no Supabase. As senhas ficam só no banco, criptografadas (`cmv_config`), e são trocadas dentro do painel ADM.
