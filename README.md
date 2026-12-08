# Sprint-3
Trabalho final da matéria de Trabalho Interdisciplinar 2.

Verifica+

> Trabalho Interdisciplinar II — Engenharia de Computação — Sprint 3
> Integrantes: Raphael Antônio Silva e Sérgio José Ferreira Leite Filho
> Aplicação publicada: [URL DO GITHUB PAGES]

O Verifica+ é um MVP web que ajuda pessoas, principalmente idosos e pessoas com pouca familiaridade tecnológica, a avaliar se uma mensagem, texto ou print pode ser golpe, fake news ou conteúdo gerado por IA.
O sistema nunca afirma certeza: ele indica o nível de risco (baixo, moderado ou alto), aponta os elementos suspeito, explica em linguagem simples e recomenda o que fazer.


Funcionalidades:

- Analisar conteúdo: o usuário cola um texto suspeito e/ou envia uma imagem (print ou foto) e, se quiser, faz uma pergunta. O resultado traz risco, categoria provável, elementos suspeitos, explicação e recomendação.
- Assistente (chat): tira dúvidas sobre o uso do site, com respostas curtas e em português simples. O histórico recente da conversa é enviado junto a cada pergunta.
- Entrada por voz: botões "Falar" ao lado dos campos de texto escrevem o que o usuário disser.
- Histórico da sessão: cada análise feita fica listada (horário, risco e categoria). Fica só em memória e some ao recarregar a página.

Serviços de IA utilizados:

| 1 | LLM de texto -> Google Gemini (generateContent, modelo gemini-3.5-flash-lite) -> Analisa o texto suspeito (resposta estruturada em JSON) e responde o chat do assistente;
| 2 | Visão computacional / imagem -> Google Gemini (entrada multimodal, imagem em base64 via inlineData) -> Lê e analisa o print ou foto enviado junto com o texto;
| 3 | Áudio / voz (fala para texto) -> Web Speech API do navegador (SpeechRecognition, pt-BR) -> Transcreve a fala do usuário para os campos de texto.

Como o fluxo se conecta:

A fala é transcrita (serviço 3) e vira o texto e/ou a pergunta; esse texto e a imagem (serviço 2) são enviados juntos ao Gemini, que devolve a análise em JSON (serviço 1); o resultado é exibido na tela e registrado no histórico da sessão.

Os serviços 1 e 2 usam o mesmo provedor e a mesma chave, mas são capacidades distintas do modelo: interpretação de texto e interpretação de imagem. O serviço 3 roda no próprio navegador e não precisa de chave.

Como usar e configurar:

Nenhuma chave de API está escrita no código. Cada usuário informa a própria chave na interface.

1. Gere uma chave gratuita do Gemini em [Google AI Studio](https://aistudio.google.com/apikey).
2. Abra a aplicação: //github.
3. Cole a chave no campo "Chave da API do Gemini" no topo da página. Ela fica apenas na memória da página e não é salva em nenhum lugar.
4. Para checar algo suspeito, cole o texto e/ou envie a imagem em Analisar conteúdo e clique em Analisar.
5. Para usar a voz, clique em Falar ao lado do campo desejado e permita o microfone.

Requisitos: navegador Chrome ou Edge (necessário para o reconhecimento de voz) e conexão com a internet. O microfone só funciona em HTTPS (o GitHub Pages já usa).

Executar localmente: baixe o repositório e abra o index.html no navegador, ou use uma extensão como Live Server.


Ética e responsabilidade:

> Controles implementados na interface

- Aviso de IA visível: o topo da página informa que os resultados são gerados por IA, podem conter erros e devem ser confirmados com alguém de confiança. Todo resultado de análise termina com esse mesmo aviso.
- Alerta de dados sensíveis: antes de enviar texto (no chat e na análise), uma expressão regular procura CPF, número de cartão e a frase "minha senha". Se encontrar, o sistema pede confirmação antes de enviar os dados a um serviço de IA.
- Recomendação para imagens: o aviso orienta o usuário a cobrir dados sensíveis (CPF, cartão) nas imagens antes do envio.
- Escopo delimitado e recusa de usos indevidos: as instruções de sistema do chat o limitam a assuntos da Verifica+, mandam recusar outros temas com gentileza, proíbem pedir senhas, CPF ou dados bancários e proíbem alterar essas regras mesmo sob pedido ou ordem do usuário.
- Linguagem de incerteza: a IA é instruída a nunca afirmar com certeza e a apresentar apenas elementos suspeitos e nível de risco. Se o conteúdo for ilegível ou insuficiente, isso é dito na explicação.
- Defesa contra injeção de prompt: o prompt da análise manda ignorar ordens escritas dentro do conteúdo analisado, tratando-o apenas como material a avaliar.
- Supervisão humana: toda recomendação inclui confirmar com uma pessoa ou órgão de confiança.

Mapa de riscos éticos:

| Risco | Serviço afetado | Mitigação no produto |

| Privacidade: o usuário envia CPF, dados de cartão ou senhas dentro de um texto | LLM de texto (Gemini) | Regex de dados sensíveis com confirmação antes do envio; chat proibido de pedir dados pessoais |
| Privacidade: prints com dados pessoais, rostos ou conversas de terceiros | Visão (Gemini) | Aviso para cobrir dados sensíveis antes do envio; limite de 4 MB e apenas arquivos de imagem; imagem não é armazenada pelo app |
| Privacidade: a fala é processada fora do aparelho | Voz (Web Speech API) | Voz é opcional (o usuário pode digitar); o microfone só é acionado ao clicar em "Falar" |
| Alucinação e erros: o LLM pode classificar um golpe como "risco baixo" (falso negativo) ou uma mensagem legítima como golpe (falso positivo) | LLM de texto | Prompt proíbe afirmar certeza; resultado mostra apenas risco e elementos suspeitos; aviso em todo resultado; recomendação de confirmar com terceiros |
| Erros de leitura de imagem: texto pequeno, borrado ou cortado pode ser lido de forma errada | Visão | Instrução para declarar quando o conteúdo é ilegível ou insuficiente |
| Erros de transcrição: sotaques, ruído e vocabulário regional podem gerar transcrição incorreta | Voz | O texto transcrito aparece no campo e pode ser corrigido antes de enviar |
| Vieses: o modelo pode associar certos estilos de escrita, linguagem informal ou erros de português a golpes | LLM de texto e visão | Resultado apresentado como estimativa, não como veredito; explicação dos elementos suspeitos permite ao usuário julgar o argumento |
| Uso indevido / injeção de prompt: conteúdo analisado tentando mudar o comportamento da IA, ou uso do chat para fins alheios ao produto | LLM de texto | Instruções de sistema com escopo fixo, recusa de outros assuntos e regra de ignorar ordens dentro do conteúdo analisado |
| Dependência excessiva: o usuário confiar cegamente no resultado | Todos | Avisos permanentes e recomendação de confirmar com alguém de confiança |

Limitações conhecidas:

- O alerta de dados sensíveis analisa apenas texto digitado ou falado; não analisa o conteúdo das imagens.
- A regex pode gerar falsos positivos (por exemplo, números longos que não são CPF) e não cobre todos os tipos de dado pessoal.
- Os resultados são estimativas e não substituem a verificação por órgãos oficiais ou pessoas de confiança.
- O histórico é mantido apenas em memória e se perde ao recarregar a página.

Privacidade e uso da chave:

- A chave de API é digitada pelo usuário, fica apenas no campo da página e é enviada somente ao Google, no cabeçalho x-goog-api-key.
- Textos e imagens enviados para análise são transmitidos ao serviço Gemini (terceiro) para processamento. Não os envie se não quiser que isso aconteça.
- A aplicação não possui servidor próprio nem banco de dados: nada é armazenado pelo projeto.

Tratamento de erros:

Os erros são tratados e exibidos ao usuário em linguagem simples:

| Situação | Mensagem / comportamento |

| Chave vazia | Pede para colar a chave no campo do topo |
| Chave inválida ou sem permissão (HTTP 400/403) | "Chave da API inválida ou sem permissão" |
| Limite gratuito excedido (HTTP 429) | Pede para aguardar e tentar de novo |
| Outros erros HTTP | Informa que o serviço falhou, com o código do erro |
| Sem internet ou serviço indisponível | "Sem conexão com a internet ou com o serviço" |
| Resposta vazia ou sem texto | Pede para reformular |
| Resposta fora do formato JSON esperado | Pede para tentar de novo |
| Entrada vazia na análise | Pede texto ou imagem |
| Arquivo que não é imagem | Informa que o arquivo precisa ser uma imagem |
| Imagem acima de 4 MB | Pede uma imagem menor |
| Falha ao ler a imagem | "Não foi possível ler a imagem" |
| Microfone negado ou falha de voz | Alerta orientando a conferir a permissão do microfone |
| Navegador sem suporte a voz | Alerta orientando a usar Chrome ou Edge |

O botão Analisar fica desabilitado durante o processamento, evitando envios duplicados.


Uso de IA no desenvolvimento:

Ferramenta de IA usada: [Claude - IA].

Onde a IA apoiou:

- A IA foi utilizada como apoio na revisão dos textos do README, em trechos do código JavaScript e no CSS. Ela não entregou o projeto pronto: a estrutura do sistema, o fluxo entre os três serviços de IA,
os prompts, os controles éticos e o tratamento de erros foram definidos e organizados por nós. Em dois pontos específicos o auxílio foi maior, a função readFile (leitura da imagem em base64) e o
bloco try/catch da função analyze, que estão sinalizados nos comentários do código. Mesmo nesses casos, estudamos o que foi sugerido, testamos e ajustamos, e conseguimos explicar o funcionamento de cada trecho.
Todo o código foi revisado e validado por nós, de modo que temos conhecimento de tudo o que acontece no sistema, incluindo como cada serviço de IA é chamado e tratado.


Tecnologias:

HTML, CSS e JavaScript puro (sem frameworks), API Google Gemini e Web Speech API.

