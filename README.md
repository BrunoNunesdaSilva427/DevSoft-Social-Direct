# DevSoft Social Direct

Mensageiro e rede social **peer-to-peer**, criptografado de ponta a ponta, que roda inteiro em **um único arquivo `index.html`**. Sem servidor de mensagens, sem banco de dados na nuvem: as conversas vão direto de um aparelho para o outro e ficam salvas, criptografadas, **somente no seu aparelho**.

> 🔒 Suas conversas são só suas.

---

## Sumário

- [Visão geral](#visão-geral)
- [Recursos](#recursos)
- [Como funciona](#como-funciona)
- [Segurança e privacidade](#segurança-e-privacidade)
- [Moderação de conteúdo](#moderação-de-conteúdo)
- [Executando](#executando)
- [Hospedagem](#hospedagem)
- [Empacotando como app Android](#empacotando-como-app-android)
- [Backup e recuperação](#backup-e-recuperação)
- [Limitações conhecidas](#limitações-conhecidas)
- [Tecnologias](#tecnologias)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Autor](#autor)

---

## Visão geral

O **DevSoft Social Direct** usa WebRTC (via [PeerJS](https://peerjs.com/)) para conectar usuários diretamente. Cada usuário é identificado por um nome de usuário (`a-z`, `0-9`, `_`, de 3 a 20 caracteres), que vira o ID do peer na rede (`dsn-<usuario>`).

Os dados ficam no **IndexedDB** do navegador, cifrados com **AES-GCM 256 bits**, com chave derivada da sua senha (PBKDF2, 200.000 iterações). Não existe recuperação de senha: quem perde a senha perde os dados.

## Recursos

### Conversas
- Conversas individuais e **grupos** (até 50 membros), com administradores, foto, link de convite e revogação de link
- **Respostas** com citação, **reações** com emoji, **encaminhamento**, **edição** e **apagar para todos**
- **Mensagens temporárias** (1 minuto, 1 hora, 24 horas, 7 dias, 30 dias)
- **Visualização única** para texto e fotos
- **Agendamento** de mensagens
- Fixar mensagens e conversas, silenciar, arquivar em pastas, selecionar várias conversas
- **Tópicos arquivados**: junte mensagens de várias conversas em um tópico e exporte
- Busca dentro da conversa e **mensagens salvas** (só texto, só neste aparelho)
- Indicadores de digitando, gravando áudio, enviando arquivo, ✓ entregue e ✓✓ lido (configurável)
- Fila de envio offline: o que não foi entregue sai quando o contato reconectar

### Mídia e arquivos
- Fotos (compactadas ou em qualidade original), vídeos, áudios e documentos de **até 100 MB** por arquivo, enviados em blocos com barra de progresso
- **Gravação de mensagens de áudio**
- **Ditado por voz** com transcrição, e tradução opcional do que foi falado

### Chamadas
- Chamadas de **áudio e vídeo**, individuais e em grupo
- **Compartilhamento de tela** e troca de câmera
- Aviso de chamada perdida, mesmo com o contato offline

### Social
- **Stories** com texto, cor ou imagem, duração escolhida (1 h a 7 dias), público selecionável, reações e respostas
- **Feed** de 48 horas com fotos, curtidas e comentários
- **Perfil** público ou privado, com opção de ocultar cada campo (foto, nome, bio, localização, telefone, e-mail, sites)
- **Busca de perfis públicos** por diretório descentralizado (MQTT)
- **Bot de anúncios** com limites de envio e uma caixa própria de anúncios recebidos, com opção de bloquear anunciante

### Experiência
- **Tradução automática** das mensagens recebidas, feita no próprio aparelho (Translator API do Chrome 138+); tradução online só se você permitir
- 8 temas: JARVIS, Clássico, Metro (Windows 8), Windows 10, Windows 11, WhatsApp, Telegram e Instagram, cada um em modo claro e escuro
- Cores personalizáveis (balões, letras, fundo, destaque) e papel de parede global ou por conversa
- Contatos que precisam aceitar o pedido antes de conversar, com bloqueio e lista de bloqueados
- Notificações locais (navegador e Android via Capacitor)
- Interface responsiva, instalável como PWA

## Como funciona

```
┌──────────┐    sinalização (PeerJS)    ┌──────────┐
│ Aparelho │ ◄────────────────────────► │ Aparelho │
│    A     │                            │    B     │
│          │ ═══ WebRTC DataChannel ═══ │          │
└──────────┘   (conteúdo cifrado E2E)   └──────────┘
```

- **Sinalização**: servidor público do PeerJS, usado só para dois aparelhos se encontrarem. Nenhuma mensagem passa por ele.
- **STUN/TURN**: servidores STUN públicos e relay TURN para redes que bloqueiam conexão direta. O relay só vê tráfego já cifrado.
- **Diretório de perfis públicos**: tópicos MQTT retidos em brokers públicos (`wss`). Só publica quem marcou o perfil como público e com nome visível.
- **Armazenamento**: IndexedDB local, tudo cifrado. Anexos ficam em um store separado, também cifrados.
- **Entrega**: ambos precisam estar online ao mesmo tempo. Mensagens pendentes ficam na fila e são enviadas quando o contato aparece.

## Segurança e privacidade

| Camada | Implementação |
|---|---|
| Dados em repouso | AES-GCM 256, chave derivada da senha com PBKDF2-SHA-256 (200.000 iterações) |
| Troca de chaves | ECDH P-256 efêmero por conexão |
| Cifra de cada mensagem | AES-GCM com chave derivada via HKDF; parâmetros (tamanho da chave, hash, salt, IV) variam por mensagem; contador anti-replay autenticado como dado adicional |
| Identidade | Par de chaves ECDSA P-256 por usuário; a chave de sessão é assinada e **fixada no primeiro contato** (TOFU) |
| Detecção de impostor | Se a chave de um contato muda, a comunicação é bloqueada até você decidir confiar ou bloquear |
| Verificação manual | Código de segurança de 30 dígitos para comparar pessoalmente ou por voz, com marca ✅ de verificado |
| Senha | Mínimo de 10 caracteres, com maiúscula, minúscula, número e símbolo |
| Backup | Arquivo `.dsn` já cifrado com a senha da conta |

Pontos de atenção:

- Os metadados de conexão (quem se conecta com quem e quando) são visíveis para o servidor de sinalização e para os servidores STUN/TURN, como em qualquer WebRTC.
- Não há recuperação de conta ou senha.
- A segurança de ponta a ponta é de responsabilidade do cliente: use sempre uma cópia confiável do app (de preferência hospedada por você).

## Moderação de conteúdo

Como não há servidor, a moderação roda **no cliente**, tanto no envio quanto no recebimento:

- Lista de palavras (pornografia, drogas, insultos, atividades ilegais, malware) com normalização de acentos, leetspeak e letras repetidas, mais listas públicas LDNOOBW atualizadas semanalmente
- Verificação de **links**: encurtadores, IPs diretos, domínios com caracteres suspeitos, imitação de marcas conhecidas, heurísticas de golpe e checagem de DNS com bloqueio de phishing/malware (DNS-over-HTTPS)
- Análise de **arquivos**: extensões perigosas, assinatura (magic bytes) incompatível, executáveis, macros, scripts embutidos em PDF/Office, ZIPs maliciosos
- Detecção de **imagens e vídeos pornográficos** no aparelho, com [NSFWJS](https://github.com/infinitered/nsfwjs) e TensorFlow.js
- Penalidades: aviso, bloqueio do remetente e **bloqueio da conta** após reincidência (3 avisos em 24 h) ou violação grave

> Por ser feita no cliente, essa moderação é uma barreira de proteção para usuários de boa-fé, não uma garantia absoluta.

## Executando

Não há build, dependências para instalar ou backend. Basta servir o `index.html` por HTTP(S).

```bash
# opção 1: Python
python3 -m http.server 8080

# opção 2: Node
npx serve .
```

Abra `http://localhost:8080` e crie uma conta.

> Recursos como câmera, microfone, área segura (`crypto.subtle`), notificações e compartilhamento de tela exigem **HTTPS** ou `localhost`.

Para testar a troca de mensagens, abra o app em dois navegadores (ou um normal e um anônimo) com usuários diferentes.

## Hospedagem

Por ser um arquivo estático, serve qualquer hospedagem estática:

- **GitHub Pages**: ative em *Settings → Pages* apontando para a branch principal
- Netlify, Vercel, Cloudflare Pages ou qualquer servidor web

Depois de hospedar, informe o endereço público em **Configurações → Convites**. Ele é usado para gerar os links de convite para o app e para grupos.

## Empacotando como app Android

O app detecta o plugin `LocalNotifications` do [Capacitor](https://capacitorjs.com/) e usa notificações nativas quando disponível.

```bash
npm init -y
npm i @capacitor/core @capacitor/cli @capacitor/android @capacitor/local-notifications
npx cap init "DevSoft Social Direct" com.devsoft.socialdirect --web-dir=www
mkdir www && cp index.html www/
npx cap add android
npx cap sync
npx cap open android
```

## Backup e recuperação

- **Configurações → Exportar tudo** gera um arquivo `.dsn` com conversas, grupos, contatos, configurações e anexos
- **Importar backup** está disponível na tela de login e nas configurações. Pede a senha do backup e substitui os dados do aplicativo
- O app lembra de fazer backup a cada 7 dias
- ⚠️ Limpar os dados do navegador, trocar de aparelho ou esquecer a senha **apaga as conversas de forma irrecuperável** se não houver backup

## Limitações conhecidas

- Entrega depende de os dois lados estarem online (não há servidor para guardar mensagens)
- Uma conta existe em um aparelho por vez; não há sincronização entre dispositivos
- Redes muito restritivas podem depender do relay TURN
- Tradução no aparelho exige Chrome 138 ou mais novo, no computador
- Diretório de perfis públicos depende de brokers MQTT públicos, sujeitos a indisponibilidade
- A moderação de imagens baixa o modelo na primeira utilização

## Tecnologias

- HTML, CSS e JavaScript puros (sem framework, sem build)
- [PeerJS](https://peerjs.com/) / WebRTC
- [MQTT.js](https://github.com/mqttjs/MQTT.js) para o diretório público
- Web Crypto API (AES-GCM, ECDH, ECDSA, HKDF, PBKDF2)
- IndexedDB
- MediaRecorder, Web Speech API, Translator e Language Detector API
- [NSFWJS](https://github.com/infinitered/nsfwjs) + [TensorFlow.js](https://www.tensorflow.org/js)
- Fontes Rajdhani e Share Tech Mono (Google Fonts)

## Estrutura do projeto

```
.
├── index.html   # o aplicativo inteiro (interface, lógica, criptografia, moderação)
└── README.md
```

## Autor

Desenvolvido por **Bruno Nunes da Silva**.

Copyright © 2026 Bruno Nunes da Silva.
