Na área de análise de dados, a inteligência artificial é algo transformador, capaz de acelerar absurdamente o ritmo de trabalho do analista e, com isso, tornando possível o desenvolvimento de novos recursos para proporcionar uma experiência melhor para os clientes e/ou público geral.

É possível otimizar funcionalidades a partir de dados obtidos previamente e então levá-los à IA. Mas é preciso entender como as IAs funcionam e como elas pensam e funcionam.

A seguir, os pontos que, para mim, foram cruciais para compreender a inteligência artificial.

## Modelos de Linguagem Grande (LLMs)
Alimentam aplicativos de IA generativa. São um tipo especializado de machine learning usado para executar tarefas de processamento de linguagem natural (PNL), como:

Determinar sentimento ou classificarde outra forma o texto em idioma natural;
Resumir um texto;
Comparar várias fontes de texto quanto à similaridade semântica;
Geração de nova linguagem natural.

## Etapas do treinamento de um modelo de transformador
1. Decompor o texto de treinamento em tokens.
2. As relações entre tokens são capturadas como vetores (inserções).
3. A força das relações entre tokens são capturadas através da atenção. Exemplo:
- Prever token após "cachorro"
- Represente "ouvi um cachorro" como vetores
- Atribua mais peso a "ouvi" e "cachorro"
- Vários tokens podem surgir depois de "cachorro". O token mais provável é adicionado à sequência. Neste caso, é "latir".

## Copilotos
São frequentemente integradosa outros aplicativos e fornecem uma maneira de os usuários obterem ajuda com tarefas comuns a partir de um modelo generativo de IA.
Os desenvolvedores podem criar copilotos que enviam prompts para LLMs e geram conteúdo para uso em aplicativos. É possível melhorar a qualidade das respostas utilizando linguagem direta, mensagens do sistema e/ou dados de fundamentação

As LLMs geralmente dão suporte ao aprendizado zero-shot no qual as respostas podem ser geradas sem exemplos anteriores. No entanto, você também pode fornecer exemplos. Os prompts podem incluir dados de fundamentação para fornecer contenxto.


## Aprendizado profundo
Cada neurônio pe uma função que opera com um valor de entrada (X) e um peso (w). A função é envolvida em uma função de ativação que determina se a saída deve ser transmitida.
