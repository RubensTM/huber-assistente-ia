# Huber — assistente de IA para base de conhecimento

O Huber é um assistente em popup para o site de base de conhecimento da equipe de TI.
A pessoa descreve o problema, ele procura nos artigos do site e responde com o passo a passo
e o link do artigo. Se não resolver, ele abre um chamado no helpdesk já com a conversa anexada.

**Ver a demonstração:** https://rubenstm.github.io/huber-assistente-ia/

## Como funciona
1. A pessoa pergunta ("não consigo entrar no Wi-Fi", "sala").
2. O Huber busca nos artigos (por palavra-chave, até com uma palavra só).
3. Responde **só com base nos artigos**, citando o link. Se não achar, admite que não sabe.
4. Botões **Resolveu / Não resolveu**: no "não resolveu", abre o formulário de chamado
   com a pergunta, o artigo sugerido e a conversa.
5. Cumprimentos ("oi", "obrigado") e assuntos fora de TI são respondidos na hora, sem gastar IA.

## O que tem aqui
- `index.html`: protótipo completo e independente (busca nos artigos, chat, avaliação e chamado simulado).
  Roda direto no navegador, sem servidor e sem chave de API.

## Versão de produção (não incluída)
Na versão real, o Huber roda dentro de um WordPress em duas partes:
- **Cérebro (PHP):** busca nos posts, chama a IA (Groq, Gemini ou Claude, com troca automática
  de modelo quando um falha), limita o número de perguntas e cria o chamado no helpdesk.
  As chaves ficam no `wp-config.php`, nunca no navegador.
- **Popup (HTML/JS):** a janela de chat que a pessoa vê.

Essa parte fica fora deste repositório porque usa configurações e conteúdo internos.

## Feito com
HTML, CSS e JavaScript puro · (produção: WordPress, PHP, API de LLM)
