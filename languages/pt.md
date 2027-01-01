# Telegram Bot de verificação de grupos · Guia de utilização

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · **Português** · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Gerencie permissões de grupo, palavras-chave, saudações, predefinições compartilhadas e abertura e fechamento de sessão no Telegram e na web. O acesso depende das permissões do proprietário e do administrador.

[Página do produto](https://krgbot.com/intl/pt/bots/groupguard?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=groupguard_pt) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Todos os bots](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/pt.md)

## Funcionalidades

- Defina correspondência de palavra-chave exata ou parcial, várias respostas, funções elegíveis e status de ativação.
- Configure até cinco mensagens de boas-vindas com conteúdo, mídia, botões e atrasos de exclusão separados.
- Salve palavras-chave e predefinições de boas-vindas e grupos de links para atualizações ao vivo.
- Configure o texto e as imagens para abrir e fechar sessões separadamente. Salve, visualize e execute ações de grupo manualmente.
- Verifique os detalhes do grupo e as permissões do bot, fixe mensagens, crie ou renove links de convite e recarregue informações.
- O proprietário gerencia os IDs de administrador e a mensagem de início global. Os administradores gerenciam apenas os grupos atribuídos a eles.

## Guia de utilização

### 1. Operações diárias

Entre no bot principal pela criação de grupos, clone conforme as instruções e entre com a chave de gestão própria. Adicione o seu bot com permissões necessárias. A propriedade é verificada pelo verdadeiro proprietário Telegram. O proprietário concede ou revoga administradores por Telegram UID e liga contas web aos UID reais. Administradores só gerem grupos autorizados, sem adicionar administradores ou alterar arranque global. Verificar grupo apenas atualiza verificação; remover desliga a configuração deste grupo na instância atual.

### 2. Mensagens e definições

Palavra exata compara toda a mensagem; difusa procura texto contido. Escolha a identidade que aciona respostas de administrador. Teste um grupo antes de guardar predefinições para vários. Cada palavra tem respostas independentes: exata/difusa, todos/admin, ativação, texto, botões e média. Até cinco boas-vindas com segundos de limpeza individuais; 0 conserva. Ligações em tempo real aplicam edições a todos os grupos ligados. Eliminar conserva o nome da ligação mas desativa palavras e boas-vindas; recriar o mesmo nome reativa. Confira âmbito e confirme limpezas e operações exatas em massa. Configure textos, imagens e botões de início/fim de aula separadamente. Guarde, pré-visualize e confirme antes de executar; mantenha silenciamentos independentes existentes. Imagens 10 MiB; animação, vídeo, documentos, áudio ou voz 50 MiB; total 100 MiB por instância. Pré-visualize após carregar; ID do bot liga automaticamente. Pode reutilizar média desta instância. Botões http, https, tg ou callback original por linha; edição avançada conserva JSON bidimensional. Regras originais guardam definições mas não mostram botões JSON no arranque ou aulas. Emoji comuns suportados, Emoji personalizados premium não.

### 3. Verificação e permissões

Confira instância, grupo e permissões. Fixar, convidar e alterar direitos exigem permissões Telegram específicas; guardar ou ligar não comprova direitos atuais. Grupo ausente: confira presença do bot e proprietário real, depois verifique novamente. Fixar exige ID real de mensagem no grupo. Há convites temporários, atualização de convites e reload. Em fila ainda exige resultado de entrega Telegram. Repor com o texto indicado limpa apenas definições desta instância, sem afetar outras ou contas de plataforma. Falhas mantêm rascunhos; releia e confira conflitos antes de guardar.

## Perguntas frequentes

### Quem pode gerenciar grupos?

O proprietário gerencia a mensagem de início global, acesso de administrador e links entre contas da web e IDs de usuário reais do Telegram. Os administradores gerenciam apenas os grupos atribuídos a eles.

### As palavras-chave e as saudações podem incluir mídia?

Carregar ou reutilizar mídia desta instância. Salve e visualize-o. O suporte de botão varia. As mensagens de início e as mensagens de abertura e fechamento de sessão não exibem botões JSON.

### Quais grupos são afetados por alterações em uma predefinição?

Verifique todos os grupos vinculados antes de editar, pois as alterações serão aplicadas imediatamente. A exclusão de uma predefinição deixa seu nome vinculado. Recriá-lo com o mesmo nome o ativa novamente.

### Por que falhou ao fixar ou criar um link de convite?

Verifique se o bot ainda está no grupo e tem as permissões de administrador necessárias. A mensagem ID deve pertencer ao grupo-alvo. Salvar configurações não pode conceder permissões Telegram.
