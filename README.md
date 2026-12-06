# Rondas de Prevenção Patrimonial — Painel de Ronda e Despacho

Painel web (mobile-first) para monitores de rondas de uma empresa de prevenção patrimonial 24h.
Pensado para uso rápido no celular, com botões grandes e visual claro.

## Funcionalidades

- Lista de postos (clientes) com prioridade (azul = mais importante, verde = normal), bairro, endereço e observação de acesso
- Busca instantânea por número, nome, bairro, endereço e observação, com ordenação natural (`14`, `14A`, `14B`)
- Filtros: prioritários, normais, pendentes e concluídos
- Botão **Abrir Rota** que abre o endereço no Google Maps
- **Marcar ronda feita** com horário e barra de progresso
- Simulador de alerta de ocorrência: tela cheia piscando, bip gerado com Web Audio API (sem arquivos de áudio) e vibração
- Login com e-mail e senha, com dois perfis:
  - **Administrador:** cadastra, edita, exclui, importa e exporta postos e libera e-mails da equipe
  - **Equipe (monitores):** só consulta a lista e usa rota, ronda e alerta
- Lista sincronizada em tempo real entre os aparelhos
- Backup em JSON (exportar e importar)

## Tecnologias

HTML, JavaScript puro, Tailwind CSS (CDN), Firebase Authentication e Cloud Firestore.
Hospedagem: GitHub Pages.

## Segurança

- Acesso por login; o cadastro aberto de contas fica desativado no Firebase
- Regras do Firestore: só o administrador escreve; só e-mails liberados leem
- Todo texto digitado é escapado antes de ser exibido (proteção contra XSS)
- O cache local de clientes é apagado ao sair da conta
- Nenhum dado de cliente fica neste repositório; a configuração do Firebase no código é pública por natureza e está protegida pelas regras

## Como configurar

1. Crie um projeto no Firebase e ative **Authentication (e-mail/senha)** e o **Cloud Firestore**
2. Registre um app Web e cole o `firebaseConfig` no `index.html`
3. Troque o e-mail em `ADMINS` pelo do administrador
4. Publique regras no Firestore em que só o e-mail do administrador possa escrever e só e-mails liberados possam ler
5. Adicione o seu domínio em Authentication → Configurações → Domínios autorizados
6. Publique no GitHub Pages

## Próximos passos

- Notificação push para alertar o segurança com o app fechado
- Perfil de cliente com botão de ocorrência
- Tailwind compilado em vez do CDN

## Autor

Criado por Ronaldo Rodrigues · © 2026
