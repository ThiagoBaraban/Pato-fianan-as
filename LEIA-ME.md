# Pato Finanças

App de controle financeiro do casal (Juliana e Thiago), no mesmo estilo do Pato GYM.
Funciona no celular (instalável) e no computador. Login com as mesmas senhas do Pato GYM.

## O que tem
- **Resumo**: receitas, despesas e saldo do mês, contas a pagar, gastos por categoria, quem gastou e os últimos 6 meses.
- **Lançamentos**: despesas e receitas com categoria, data, quem, forma de pagamento, parcelas e "já paguei".
- **Metas**: limite mensal por categoria e cofrinhos (metas de economia com prazo).
- **Mais**: contas fixas que se repetem todo mês, exportar planilha (CSV), backup e restaurar.

## Como publicar
1. Extraia o zip e envie a pasta inteira no Netlify (Drag and drop), como um site novo.
2. Deixe o projeto como **público** (Project configuration > General > Visitor access).
3. Abra o endereço no celular e instale pelo Chrome (menu ⋮ > Instalar app).

## Banco de dados
Usa o mesmo banco Firebase do Pato GYM, na pasta `treino/` (`treino/fin-meta` e `treino/fin-AAAA-MM`),
então as regras que você já criou funcionam sem mudar nada. O endereço está em `DB_URL`, no começo do script do `index.html`.
Deixando `DB_URL` vazio, os dados ficam só no aparelho.


## Versão 2: privacidade e instalar

- Cada pessoa vê só os próprios lançamentos, contas fixas e limites. O que for marcado "Do casal" aparece para os dois (com "pago por ...").
- Os dados ficam no Firebase em `treino/fin-juliana-...`, `treino/fin-thiago-...` e `treino/fin-casal-...`. Cada aparelho só baixa o seu espaço e o do casal.
- Os dados da versão 1 (`treino/fin-meta` e `treino/fin-AAAA-MM`) ficam sem uso; pode apagar no console do Firebase.
- Aviso: a separação é feita pelo app. Como as regras do Firebase estão abertas, alguém técnico com o endereço do banco ainda conseguiria ler. Privacidade total exige Firebase Authentication.
- O botão "Instalar app no celular" fica sempre visível (tela de entrada e Mais). Se o Chrome não abrir a instalação direto, mostra o passo a passo.
