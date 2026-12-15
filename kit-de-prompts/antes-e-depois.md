# Antes e depois de um prompt

Exercício da aula "O trade-off do contexto: Context Rot, Lost in the Middle, custo e latência".

O prompt escolhido é o que eu uso para pedir posts do LinkedIn. A versão de antes é como eu escrevia, com muito contexto e o pedido principal perdido no meio. A versão de depois é enxuta, com o pedido principal no começo e repetido no fim.

## Números

| | Antes (longo) | Depois (enxuto) |
|---|---|---|
| Palavras no prompt | 439 | 149 |
| Caracteres no prompt | 2477 | 811 |
| Palavras na resposta | 348 | 247 |
| Onde está o pedido | No meio do texto | No começo e no fim |

O prompt enxuto tem cerca de 66% menos palavras. Como entrada e saída são cobradas por token, o custo e o tempo de cada chamada caem na mesma direção.

## Os dois prompts

<table>
<tr><th width="50%">Antes</th><th width="50%">Depois</th></tr>
<tr>
<td valign="top">

```text
Oi, Claude! Antes de qualquer coisa, deixa eu te dar bastante contexto, porque acho que quanto mais você souber, melhor fica o resultado.

Eu sou engenheiro de IA num banco. Entrei há pouco tempo, então ainda estou me acostumando com o ritmo de uma empresa grande, com as aprovações, com a parte de governança e segurança de dados, que é bem mais pesada do que eu estava acostumado. Antes disso eu trabalhava com desenvolvimento de software, então tenho uma base boa de código, mas IA generativa em produção é relativamente nova pra mim e estou estudando bastante.

Nas últimas semanas comecei um curso de IA aplicada. O curso tem aulas curtas e provas rápidas, e eu estou montando um repositório público no GitHub com o que vou fazendo. Já criei um CLAUDE.md, uma skill pra posts de LinkedIn e agora estou montando um kit de prompts.

Sobre o LinkedIn, eu quero postar com mais frequência, umas duas vezes por semana, mas não quero virar aquele perfil que posta qualquer coisa. Tenho colegas que escrevem posts cheios de emoji, frases tipo "saia da zona de conforto" e listas com dois-pontos em todo lugar, e eu acho isso meio cansativo. Prefiro um tom técnico, positivo, pé no chão, de profissional sério. Também não gosto de post muito comprido, acho que tamanho médio funciona melhor. E gosto de receber duas versões pra escolher.

Bom, o que eu queria agora é um post sobre a aula que acabei de ver, chamada "O trade-off do contexto: Context Rot, Lost in the Middle, custo e latência". O que me chamou atenção foi que colocar mais contexto no prompt nem sempre melhora a resposta, que o modelo presta menos atenção no que fica no meio de um texto longo, e que cada token a mais custa dinheiro e tempo de resposta. Na prática isso muda como a gente escreve prompt em produção, principalmente num lugar com volume alto como um banco.

Outras coisas que podem ser úteis. Meu chefe e alguns colegas do time me seguem, então não quero nada que pareça que estou expondo coisa interna. Não cite números internos nem projetos. Se quiser, pode sugerir hashtags, mas poucas. Também me fala qual seria um bom horário pra postar, ouvi dizer que terça de manhã é bom mas não sei se é verdade. E se tiver alguma ideia de imagem pra acompanhar o post, pode sugerir também, mas não precisa gerar a imagem.

Ah, e talvez seja relevante: às vezes eu escrevo tarde da noite e o texto sai meio confuso. Se perceber alguma coisa estranha no que eu escrevi aqui, pode ignorar.

Valeu, capricha!
```

</td>
<td valign="top">

```text
Escreva duas versões de um post para o LinkedIn sobre a aula "O trade-off do contexto: Context Rot, Lost in the Middle, custo e latência".

Quem escreve
Engenheiro de IA num banco, recém-chegado a IA generativa em produção.

O que o post precisa dizer
- Mais contexto no prompt nem sempre melhora a resposta (context rot).
- O modelo aproveita pior o que fica no meio de um texto longo (lost in the middle).
- Cada token a mais custa dinheiro e tempo de resposta.
- Em produção, com volume alto, isso muda a forma de escrever prompt.

Regras
- Sem dois-pontos, sem emoji, sem frases de coach.
- Tom técnico, positivo e pé no chão.
- Entre 120 e 180 palavras por versão.
- Nada de dados ou projetos internos.

Repetindo o pedido: duas versões de um post para o LinkedIn sobre essa aula, seguindo as regras acima.
```

</td>
</tr>
</table>

## As duas respostas

Respostas geradas pelo Claude, uma para cada prompt, sem outras instruções.

<table>
<tr><th width="50%">Resposta ao prompt longo</th><th width="50%">Resposta ao prompt enxuto</th></tr>
<tr>
<td valign="top">

<p>Aqui estão as duas versões do post, mais as sugestões de hashtags, horário e imagem que você pediu.</p>
<p><strong>Versão 1</strong></p>
<p>Vi esta semana uma aula sobre o trade-off do contexto em modelos de linguagem e ela mexeu com uma intuição que eu tinha.</p>
<p>A ideia de que mais contexto sempre ajuda não se sustenta. Quando o prompt cresce demais, a qualidade da resposta pode cair, o chamado context rot. E o modelo tende a aproveitar pior o que fica no meio de um texto longo, efeito conhecido como lost in the middle.</p>
<p>Tem também o lado operacional. Cada token a mais custa dinheiro e aumenta o tempo de resposta. Em ambiente de alto volume, isso deixa de ser detalhe e vira decisão de arquitetura.</p>
<p>Minha conclusão prática é escrever prompts mais enxutos, com o pedido principal no começo e repetido no fim, levando só o contexto que muda a resposta.</p>
<p>Sigo estudando e testando. Como vocês equilibram contexto e custo nos seus projetos?</p>
<p><strong>Versão 2</strong></p>
<p>Uma lição simples desta semana, mais contexto não é sinônimo de resposta melhor.</p>
<p>Estudei o trade-off do contexto em LLMs e três pontos ficaram. Prompts muito longos degradam a qualidade. Informação no meio do texto recebe menos atenção do modelo. E cada token extra pesa no custo e na latência.</p>
<p>Em produção, com milhares de chamadas por dia, esses três efeitos se somam rápido. Por isso estou revendo meus prompts com um critério direto. O que não muda a resposta sai, e o pedido principal aparece no início e no fim.</p>
<p>É um ajuste pequeno no texto que gera ganho real em qualidade, custo e tempo.</p>
<p><strong>Hashtags</strong><br>#InteligenciaArtificial #LLM #EngenhariaDePrompt</p>
<p><strong>Horário</strong><br>Não existe um horário comprovado que funcione para todo mundo. Terça a quinta de manhã costuma ser uma boa aposta para público profissional, mas o melhor é testar alguns horários e comparar o alcance nas estatísticas do próprio post.</p>
<p><strong>Imagem</strong><br>Um gráfico simples com o tamanho do prompt no eixo horizontal e a qualidade da resposta no eixo vertical, subindo no começo e caindo depois. Funciona bem e não expõe nada interno.</p>

</td>
<td valign="top">

<p><strong>Versão 1</strong></p>
<p>Esta semana estudei o trade-off do contexto em modelos de linguagem e revi uma ideia que eu tinha como certa.</p>
<p>Mais contexto nem sempre melhora a resposta. A partir de certo tamanho, a qualidade cai, o chamado context rot. E o que fica no meio de um texto longo tende a ser menos aproveitado pelo modelo, o efeito lost in the middle.</p>
<p>Há ainda custo e latência. Cada token extra é pago e deixa a resposta mais lenta. Em produção, com volume alto, isso aparece rápido na conta e na experiência do usuário.</p>
<p>Na prática, estou mudando a forma de escrever prompts. Pedido principal no começo e repetido no fim, e só o contexto que realmente muda o resultado.</p>
<p>Prompt bom não é o mais completo, é o que diz o necessário.</p>
<p><strong>Versão 2</strong></p>
<p>Uma descoberta desta semana nos estudos de IA generativa é que o tamanho do prompt tem preço.</p>
<p>Três efeitos explicam isso. Contexto em excesso degrada a qualidade da resposta. Informação posicionada no meio de um texto longo recebe menos atenção do modelo. E cada token adicional soma custo e tempo de resposta.</p>
<p>Isoladamente parecem detalhes. Em um sistema com alto volume de chamadas, viram decisões de engenharia com impacto direto em qualidade, orçamento e experiência.</p>
<p>O ajuste que estou adotando é simples. Cortar o que não altera o resultado, colocar o pedido principal no início e repeti-lo no final.</p>
<p>Escrever menos, com mais intenção, tem dado respostas melhores e mais baratas.</p>

</td>
</tr>
</table>

## O que observei

- As duas respostas seguiram as regras de estilo, sem dois-pontos e sem emoji nos posts.
- No prompt longo, parte da resposta foi para pedidos laterais (hashtags, horário, imagem). O texto ficou maior e menos focado no que eu precisava.
- No prompt enxuto, a resposta veio só com as duas versões, no tamanho pedido.
- Boa parte do contexto do prompt longo não mudava o resultado (minha trajetória, o curso, escrever tarde da noite). Tirar isso não piorou o post.
- Com um modelo forte e um prompt deste tamanho, a diferença de qualidade em uma única execução é pequena. O ganho mais claro está em custo, latência e foco. Em prompts bem maiores, ou com documentos anexados, o efeito lost in the middle tende a pesar mais.

## Regra que vou seguir

Pedido principal no começo, repetido no fim, e só o contexto que muda a resposta.
