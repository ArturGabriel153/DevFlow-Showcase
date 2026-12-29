![DevFlow](preview.jpg)

# DevFlow

**Aprender a programar com cara de jogo.**

Projeto de estudo. [Ver a página](https://arturgabriel153.github.io/DevFlow-Showcase/), [ver o portfólio](https://portifolio-pessoal-puce-chi.vercel.app).

## O problema

Curso longo é fácil de abandonar, e os aplicativos que prendem costumam cobrar assinatura ou gastar com IA a cada exercício.

## A solução

Lições curtas numa trilha, com XP, ofensiva de dias e liga semanal. O conteúdo vem de acervos abertos e a correção roda no próprio aparelho.

| 800+ | R$ 0 |
|:---:|:---:|
| lições traduzidas | de custo recorrente |

## Telas

Telas do próprio sistema, com dados fictícios.

<img src="imagens/01.jpg" alt="Liga da semana e missões">

*Liga da semana e missões*

<img src="imagens/02.jpg" alt="Lição com casos de teste">

*Lição com casos de teste*

<img src="imagens/03.jpg" alt="Trilha">

*Trilha*

<img src="imagens/04.jpg" alt="Perfil e calendário de estudo">

*Perfil e calendário de estudo*

<img src="imagens/05.jpg" alt="No celular" width=260>

*No celular*

## O que ele faz

- **Trilha por linguagem.** Unidades com desafio no final.
- **Correção na hora.** O código roda contra casos de teste dentro do navegador.
- **Missões do dia.** Metas pequenas que rendem XP.
- **Ligas e ranking.** Disputa semanal com outras pessoas.
- **Calendário de estudo.** Os últimos dias, para não quebrar a sequência.
- **Notícias da área.** Leitura curta para fechar o dia.

## O caminho

```mermaid
flowchart LR
    e0["Abre a trilha"] --> e1
    e1["Escreve o código"] --> e2
    e2["Correção local"] --> e3
    e3["XP e sequência"] --> e4
    e4["Próxima lição"]
```

## Decisões de projeto

### O navegador é o corretor

O código do aluno roda num Web Worker isolado e com tempo limite. Laço infinito não trava a tela e não existe servidor para pagar.

### Conteúdo com licença

As lições vêm de acervos abertos, com a fonte e a licença mostradas em cada uma.

### Pontuação num lugar só

XP, sequência e liga passam por um único módulo, então a regra não diverge entre telas.

## Tecnologias

React, Vite, Tailwind CSS, Firebase Auth, Supabase RLS, Edge Functions, Web Worker.

## Sobre este repositório

Aqui está só a página de apresentação, em HTML, CSS e JavaScript puro. Para ver no computador, abra o `index.html`. O código do sistema é privado, e nenhum dado mostrado é real.

Feito por [Artur Gabriel](https://portifolio-pessoal-puce-chi.vercel.app).
