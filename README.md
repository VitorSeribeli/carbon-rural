# Carbon Rural

Plataforma web que aproxima pequenos e médios produtores rurais do mercado de créditos de carbono.

Medalha de Prata no CICSIC 2026, congresso de inovação e tecnologia (mais de 300 projetos inscritos e 50 finalistas).

Acesse o projeto: https://vitorseribeli.github.io/carbon-rural/

## Sobre o projeto

O mercado de créditos de carbono costuma parecer distante para quem tem propriedades menores. O Carbon Rural facilita esse acesso: o produtor estima quanto sua área pode render e vê quais documentos precisa providenciar para certificar os créditos.

## Demonstração

Formulário de entrada de dados:

![Formulário da calculadora](formulario.png)

Resultado, diagnóstico e checklist de documentos:

![Resultado da calculadora](resultado.png)

## Funcionalidades

A calculadora funciona em três etapas:

1. **Dados da propriedade:** nome do produtor, área total (hectares) e período pretendido (anos).
2. **Vegetação e prática:** tipo de vegetação predominante (mata nativa, cerrado, pastagem, cana-de-açúcar ou soja) e prática sustentável adotada (plantio direto, recuperação de pastagem, preservação de mata nativa, integração lavoura-pecuária-floresta ou sistemas agroflorestais).
3. **Preço de mercado:** preço da tonelada de CO2, ajustável de R$ 50 a R$ 400.

Com esses dados, o sistema apresenta:

- Carbono sequestrado por ano e total de créditos no período, em toneladas de CO2;
- Receita estimada para o produtor;
- Diagnóstico de potencial (alto, médio ou baixo);
- Checklist dos documentos necessários para a certificação: CAR, documentação fundiária, evidências de manejo sustentável e laudo técnico de certificadora independente;
- Opção de imprimir ou salvar o resultado em PDF.

## Como o cálculo funciona

```
créditos por ano   = área (ha) x fator de sequestro (t CO2/ha/ano)
créditos no período = créditos por ano x anos
receita estimada   = créditos no período x preço por tonelada
```

O fator de sequestro varia conforme a combinação entre vegetação e prática sustentável. O resultado é uma estimativa baseada em médias de referência; o valor real depende de auditoria e certificação independente.

## Tecnologias

- HTML
- CSS
- JavaScript (sem frameworks ou bibliotecas externas)

## Como executar

Não é necessário instalar nada.

1. Baixe o arquivo `index.html` deste repositório.
2. Abra-o em um navegador.

## Equipe

Projeto desenvolvido em dupla, em todas as etapas (ideação, estruturação e programação):

- [Vitor Luiz Seribeli](https://github.com/VitorSeribeli)
- [Luís Felipe Neves Pepato](https://github.com/luispepato)

## Próximos passos

- Obter o preço do CO2 automaticamente por meio de uma API.
- Tornar o checklist de documentos interativo, permitindo ao produtor marcar o que já possui.
