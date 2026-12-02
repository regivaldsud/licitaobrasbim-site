<div align="center">

# SITE DO LICITAOBRASBIM

**Site institucional do LicitaObrasBIM (antes LicitaBIM), plataforma de licitações públicas, do edital ao contrato.**

</div>

<div align="justify">

## 1 O QUE É

Este repositório contém o site institucional do LicitaObrasBIM, programa da família SIGER voltado a empresas e escritórios que participam de licitações públicas regidas pela Lei nº 14.133/2021. O site apresenta o programa a potenciais clientes, mostra as telas reais e reúne as informações de contato, preço e condições de uso.

Trata-se de uma página única, estática e sem etapa de compilação, publicada pelo GitHub Pages. O código do programa fica em outro repositório (`regivaldsud/licitaobrasbim`).

## 2 O QUE FAZ

- **Apresentação dos módulos**: descreve, com capturas de tela, cada etapa atendida pelo programa (Busca por área, Consultas salvas, Processo 360°, Tempo real, Fornecedores, Editais, Ler edital, Parecer de habilitação, Sessão pública, Agenda, Clientes, Documentação e Relatórios).
- **Rotina de uso**: a seção "Um dia real com o LicitaBIM" mostra, hora a hora, como o programa acompanha o trabalho diário.
- **Galeria de telas**: capturas reais do programa, geradas com dados fictícios pelos testes automatizados.
- **Limites declarados**: a seção "O que o LicitaBIM não promete" deixa claro que o programa organiza o processo, mas não garante resultado nem substitui a leitura do edital.
- **Preço e implantação**: apresenta a licença e o serviço de implantação e suporte.
- **Formulário de contato**: valida o CNPJ informado e monta a mensagem pronta para envio por WhatsApp ou por e-mail, conforme a configuração do site.
- **Interface responsiva**: menu próprio para celular, topo fixo ao rolar a página e animações de entrada das seções.

## 3 TELAS

<p align="center"><b>Figura 1 – Tela inicial</b></p>
<p align="center"><img src="docs/telas/01-tela-inicial.png" width="900" alt="Tela inicial"></p>
<p align="center"><sub>Fonte: captura de tela do SITE DO LICITAOBRASBIM (2026).</sub></p>

## 4 COMO INSTALAR

O site não precisa de instalação. Ele está publicado em **https://regivaldsud.github.io/licitaobrasbim-site/** e abre em qualquer navegador moderno, no computador ou no celular.

A página de *Releases* deste repositório traz o instalador do programa para Windows (`LicitaObrasBIM-Setup.exe`); as condições de uso constam nas notas de cada versão.

## 5 COMO USAR

1. Abrir o endereço do site no navegador.
2. Percorrer as seções pelo menu do topo para conhecer os módulos e as telas.
3. Preencher o formulário de contato com o nome e o CNPJ da empresa.
4. Enviar a mensagem gerada pelo próprio site, pelo WhatsApp ou pelo e-mail.

## 6 DADOS E SEGURANÇA

O site é estático: não possui servidor, banco de dados nem cadastro. Os dados digitados no formulário não ficam gravados no site; eles servem apenas para montar a mensagem que o próprio visitante envia pelo aplicativo de mensagens ou de e-mail. As capturas de tela usam somente dados fictícios produzidos pelos testes do programa.

## 7 DESENVOLVIMENTO

Tecnologias: HTML, CSS e JavaScript puros, em página única, sem compilação.

| Arquivo ou pasta | Conteúdo |
|---|---|
| `index.html`, `styles.css`, `script.js` | Página, estilos e comportamento |
| `img/` | Capturas reais do programa, copiadas de `docs/img/` do repositório do programa (dados fictícios dos testes) |
| `fonts/` | Inter e Material Symbols (licenças OFL e Apache 2.0) |

As configurações de publicação (endereço de download do instalador e canais de contato) ficam no objeto `CONFIG`, no topo de `script.js`. Com `DOWNLOAD_URL` vazio, o botão de download leva ao formulário de contato.

Para publicar, basta enviar as alterações ao ramo principal: o GitHub Pages serve os arquivos da raiz (o arquivo `.nojekyll` desativa o processamento Jekyll).

© 2026 LicitaBIM. Todos os direitos reservados.

</div>

---

<div align="center"><sub>Família SIGER — abre e atualiza pelo SIGERALL.</sub></div>
