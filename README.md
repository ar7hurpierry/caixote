# Caixote

**Electron · React · TypeScript · SQLite · Playwright**

Sistema desktop de gestão para distribuidores de hortifruti. Fiz para o negócio do meu pai e do sócio dele, um galpão que compra verdura direto do produtor, classifica e revende no Ceasa. Antes, tudo era anotado em caderno. O programa nasceu como uma planilha, virou um app instalado no galpão e já passou por várias versões com eles usando.

![Painel do Caixote](imagens/painel.png)

## O problema

Num distribuidor de hortifruti, cada carga tem uma conta própria: o produtor recebe por caixa, mas antes da venda entram frete por quilômetro, imposto, máquina, diária de funcionário, e parte das caixas rende ou se perde no caminho. No caderno ninguém sabia de verdade qual verdura dava lucro, qual comprador estava devendo e qual produtor ainda não tinha sido pago.

No Caixote, cada lançamento é uma compra com todas as despesas daquele lote e a venda do outro lado. A partir disso o programa monta o resto sozinho: lucro por dia, por mês, por verdura e por cliente, o que falta receber e o que falta pagar.

![Lançamentos do mês](imagens/lancamentos.png)

## O que ele faz

Além dos lançamentos e do painel, tem a tela de despesas, que separa o custo de cada lote dos gastos do galpão (energia, combustível, manutenção). Tem contas a pagar com aviso do Windows nos dias antes do vencimento, empurrando para o próximo dia útil quando cai em fim de semana ou feriado. Tem controle de funcionários e pagamentos, cadastro de produtores, clientes, verduras e veículos.

A tela de estoque mostra o que vender primeiro, pela validade de cada lote, e controla as caixas retornáveis: quantas estão vazias, com mercadoria, na estrada ou com um cliente, e de quem é cada uma. Quando um caminhão volta, a conferência pede de onde vieram as caixas e só grava se a soma fechar. O que chega a mais fica separado até alguém identificar.

As entregas têm destino, paradas e frete próprio ou contratado, com o que falta pagar ao transportador. O planejamento de compra diz até quanto dá para pagar ao produtor e estima quanto comprar, a partir do histórico. A tela de mercado reúne preços de referência da CeasaMinas e da Conab, ou de uma planilha, e nunca muda um preço já registrado.

Um mesmo lote pode ser vendido para vários compradores, cada um com suas caixas, seu preço e seu recebimento, e o lançamento mostra quando só parte foi recebida. Dá para anexar o comprovante de cada pagamento, como a foto do vale, do cheque ou do Pix, inclusive colando com Ctrl+V.

Os relatórios saem prontos para imprimir ou salvar em PDF: extrato de vendas para o comprador e um relatório interno de resultado, além do resultado de cada cliente, com filtro por período, cliente, produtor, verdura e classificação. Também dá para exportar tudo para Excel.

| | |
|---|---|
| ![Despesas](imagens/despesas.png) | ![Relatórios](imagens/relatorios.png) |

*As telas acima usam um banco de dados fictício, gerado para testes. Nenhum dado real de cliente aparece aqui.*

## Como foi feito

Electron com React 19, TypeScript e Tailwind 4 na interface. O banco é SQLite rodando via sql.js dentro do processo principal do Electron, gravado em disco de forma atômica (escreve num arquivo temporário e troca), com um backup por dia. Se o arquivo de dados for danificado, por falta de energia no meio de uma gravação, por exemplo, o programa oferece a cópia de segurança mais recente que abre inteira e guarda o arquivo com defeito em vez de apagar. Gráficos com Recharts, componentes acessíveis com Radix.

Algumas decisões que valeram a pena:

Os dados ficam em `AppData`, fora do OneDrive e da proteção contra ransomware do Windows, que bloqueavam a gravação em algumas máquinas. Na versão empacotada para a Microsoft Store isso muda, porque a loja apaga o `AppData` do pacote ao desinstalar; o programa detecta que está rodando pela loja e usa outra pasta, copiando os dados da versão antiga na primeira abertura.

Os comprovantes ficam numa pasta ao lado do banco, e não dentro dele, porque o banco é gravado inteiro a cada alteração. No banco vai só o registro de cada arquivo.

O saldo das caixas é calculado pelo conjunto dos registros, e não pela ordem em que foram digitados: lançar a venda antes ou depois da viagem dá o mesmo resultado. Um registro que tiraria de um lugar mais caixas do que há não é gravado, e o que não fecha aparece com nome em vez de virar um número negativo. Os testes comparam milhares de históricos sorteados com uma segunda conta, escrita à parte.

Os custos podem ser digitados no total, por caixa ou por quilômetro. Trocar de um para outro converte o valor, e o que foi combinado continua guardado, para que nenhuma troca mude um centavo.

Para testar desempenho sem usar dados do cliente, escrevi um gerador de banco fictício que cria quatro anos de movimento (mais de 7 mil lançamentos) e scripts que medem o tempo de cada tela e conferem o layout em nove tamanhos de janela, do notebook pequeno ao monitor grande.

Os testes de ponta a ponta usam Playwright controlando o próprio Electron, com axe-core para checar acessibilidade. As regras de vencimento e dias úteis têm testes unitários próprios, porque erro ali vira multa.

O instalador é NSIS em português, e o pacote `.appx` para a Microsoft Store já está pronto (é o caminho para o Windows não mostrar o aviso de "fornecedor desconhecido" sem pagar certificado).

## Situação

Versão atual: 2.11.3. O programa está em uso no galpão. Estou preparando para oferecer a outros distribuidores, por isso o código-fonte é privado. Se você está avaliando meu trabalho e quer ver o código, me chame que eu libero o acesso.

Arthur Pierry Costa · Ciência da Computação, Centro Universitário Dom Helder Câmara (BH) · arthurpierry78@gmail.com
