# Rachaí

App simples de organização financeira para dividir gastos em grupo (casa, viagem, mercado), no estilo do Splitwise. Funciona no celular como um app instalado, inclusive offline.

**Acesse:** https://matheuscorradii.github.io/Rachai/

## O que ele faz

- **Pessoas:** cadastre quem divide as contas, busque pelo nome, edite e guarde a chave Pix para copiar na hora de pagar.
- **Meu saldo:** diga quem é você e o Início mostra quanto você deve ou recebe.
- **Quanto cada um gastou:** no Início, a parte de cada pessoa nos gastos do mês e quanto ela pagou do bolso.
- **Gastos:** registre descrição, valor, data e quem pagou, e escolha entre quem dividir (todos ou só algumas pessoas). Dá para editar ou apagar qualquer gasto depois.
- **Quem deve a quem:** o app calcula o saldo de cada um e sugere o menor número de transferências para acertar as contas.
- **Gasto fixo:** aluguel, internet e outros entram sozinhos todo mês, até você encerrar.
- **Compra parcelada:** informe o valor total e em quantas vezes foi (até 24x). Cada parcela entra sozinha no mês dela.
- **Divisão por salário:** com os salários preenchidos, os saldos do Início e o botão Quitar seguem a proporção de cada um.
- **Meses em aberto:** o Início mostra um mês por vez e avisa quando algum mês anterior ainda tem conta para acertar.
- **Acertos:** registre os pagamentos entre as pessoas, ou toque em "Pago" na sugestão.
- **Caixinha Pix:** controle à parte de um valor já pago (ex.: alimentação). Adicione valor, abata os gastos e veja o saldo. Ela não entra na divisão de contas.
- **Backup:** exporte e importe os dados em um arquivo `.json`.

## Instalar no Android

1. Abra o link acima no **Chrome**.
2. Toque em **⋮** → **Adicionar à tela inicial** (ou **Instalar app**).
3. Abra uma vez com internet. Depois ele funciona offline.

## Seus dados

- Os dados ficam salvos no aparelho e também **online, no Supabase**, para sincronizar entre os celulares do grupo. Isso inclui pessoas, gastos, acertos, caixinha, salários e chaves Pix.
- Cada grupo tem um **código**. Não há login: **quem tem o código vê e edita tudo do grupo**. Compartilhe só com quem divide as contas com você.
- Sem internet o app continua funcionando e envia as alterações quando a conexão voltar.
- Apagar um grupo no app remove só a cópia do aparelho; a versão online continua acessível pelo código.
- Use **Exportar** de vez em quando para ter uma cópia.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | Telas e lógica do app |
| `style.css` | Visual (cores, temas claro e escuro) |
| `manifest.json` | Nome, ícone e cores para instalar no celular |
| `sw.js` | Guarda o app em cache para abrir offline |
| `icon.svg`, `icon-*.png` | Ícones do app |
| `supabase.sql` | Tabela e funções da sincronização online |
