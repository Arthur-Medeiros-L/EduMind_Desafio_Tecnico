# EduMind$ — Microlição e Quiz Interativo (TT-2)

 ---

##  a) instruções para abrir ou rodar o projeto

Clone ou baixe o repositório em seu computador.
Abra o arquivo `index.html` com algum navegador, como o chrome.
Para visualisar o código, você pode abrir o arquivo index.html em algum editor de texto/código ou inspecione a página pelo navegador que preferir.

---

##  b) as decisões que tomadas no desenvolvimento

* Arquitetura em página única (SPA) com controle de estado por classes:em vez de criar diferentes páginas html, havia somente a página index e telas e elementos ocultos aparecem e na tela quando acionados via javascript.
* Estrutura base inicial foi espelhada do arquivo pagina_teste.html para facilitar aproximação da estrutura visual do mockup.
* Estrutura de dados do quiz: perguntas, alternativas e outros dados personalizados individuais foram organizados no array `perguntas` para melhor uso de múltiplos dados de mesmo caráter.

---

## c) Melhorias de acessibilidade (Parte 2)

* Semântica e estrutura de títulos/landmarks: uso de elementos semânticos (`<header>`, `<main>`, `<section>`) e hierarquia de títulos (`<h1>`, `<h2>`, `<h3>`) em vez de blocos genéricos sem estrutura.

---

## d) Relatório de testes (Parte 3)

* a. título do problema: Rota `dicas-de-economia` não existe
* b. passos para reproduzir: Click no link ligado ao texto `Ver dicas de economia`
* c. resultado esperado: Ao clicar, é aberta uma nova página com dicas de economia.
* d. resultado obtido: erro de página não encontrada.
* e. gravidade (baixa, média ou alta): Graavidade média, pois, apesar de ser um erro de funcionamento nítido ao usuário, a funcionalidade é opicional ao funcionamento da página e seu propósito. Portaanto, o usuário consegue permanecer utilizando a página do simulador de meta sem acessar a pagina de dicas enquanto a equipe descobre e resolve o problema.
* f. dispositivo ou navegador usado: navegador Opera GX.

* a. título do problema: Página não é responsiva no celular
* b. passos para reproduzir: Abrir o arquivo html em algum navegador pelo celular ou abrir o arquivo por um navegador no computador e ativar a opção do modo de visualização de celular.
* c. resultado esperado: Elementos adequados à tela vertical dos celulares.
* d. resultado obtido: elementos se extendem horizontalmente mais do que se pode ver na tela do celular sem arrastar a tela para os lados.
* e. gravidade (baixa, média ou alta): gravidade alta, pois, apesar de ainda ser possível navegar pela página no celular, a falta de adaptação para dispositivos mobile é gritante para os padrões atuais, visto que os dispositivos de dominância de uso são justamente celulares e um design de resistência ao maior público de uma marca online é fatal para o alcance da base de usuários.
* f. dispositivo ou navegador usado: Galaxy A15 - Chrome.

* a. título do problema: Botão `Limpar` não limpa a mensagem de resultado e não oculta o a caixa também
* b. passos para reproduzir: aperte no botão `Calcular`, tendo preenchido os formulários ou não, então aparece a caixa de resultados. Ao clicar no botão `Limpar`, nem são limpados os resultados do calculo (caso os formulários tenham sido preenchidos) nem a caixa some.
* c. resultado esperado: Sumir a caixa com os resultados da conta.
* d. resultado obtido: não somem.
* e. gravidade (baixa, média ou alta): gravidade baixa, pois este problema não afeta o funcionamento do simulador de meta que pode continuar sendo utilizado mesmo com a falha do botão `Limpar`. 
* f. dispositivo ou navegador usado: navegador Opera GX.

* a. título do problema: arredondamento incorreto da quantidade de semanas.
* b. passos para reproduzir: (Exemplo) colocar 100 de valor da meta e 15 no poupado por semana. Clicar em `Calcular`.
* c. resultado esperado: Resultar em 7 semanas para atingir a meta, pois é primeiro número inteiro de semanas a ultrapassar a meta (15 * 7 = 105).
* d. resultado obtido: Resulta em 6 semanas pois o resultado está sendo arredondado para baixo. Seguindo o mesmo exemplo anterior, 100 / 15 é igual a 6,666... e ao ser arredondado para baixo, vira 6, o que é exibido ao usuário.
* e. gravidade (baixa, média ou alta): gravidade alta, pois isto afeta diretamente no funcionamento do simulador de meta. Calcular uma meta de forma errada pode prejudicar imensamente o planejamento do usuário.
* f. dispositivo ou navegador usado: navegador Opera GX.

---

## e) Declaração de uso de inteligência artificial
Usei IA neste desafio? (X) Sim ( ) Não
| Parte do desafio | Ferramenta de IA (nome e versão) | Para que usei | O que mudei ou conferi depois |
|---|---|---|---|
| quiz | Gemini | explicar um conceito (elementos ocultos com CSS), gerar código (parte lógica), corrigir erros | Ajustei os IDs e nomes de variáveis no arquivo `index.html`, preenchi os enunciados das perguntas 2 e 3 e testei todo o fluxo no navegador. |
| estrutura da tela | Gemini | gerar código, revisar ou melhorar o código | Estruturei as seções `#tela-quiz` e `#tela-resultado` com a classe `.oculto` e ajustei o alinhamento do `.container` e do cabeçalho para ficarem centralizados como eu queria. |
| estilo e responsividade | Gemini | revisar ou melhorar o código, corrigir erro | Conferi o layout responsivo e fiz outros ajustes estilísticos menores. |