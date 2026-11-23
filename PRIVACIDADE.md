# Política de Privacidade — SceneVoice

Vigente desde 23 de novembro de 2026.

Vale para o SceneVoice Studio (PC, inclusive a versão da Steam) e o SceneVoice: Dublagem (Android). O SceneVoice não pede conta, não mostra anúncios e não usa rastreadores: seus vídeos, gravações e projetos ficam no seu aparelho e só saem quando você usa um recurso online descrito abaixo.

## Resumo

- **Sem conta e sem cadastro.** Você usa o app sem informar nome, e-mail ou telefone.
- **A IA roda no seu aparelho.** Transcrição e separação de voz acontecem no seu PC ou celular; nada é enviado para servidor de IA.
- **Sem anúncios, sem rastreadores, sem venda de dados.** O app não tem ferramentas de análise de uso nem de publicidade.
- **Só sai o que você manda sair.** Quando você abre uma sala Collab, traduz falas ou importa um vídeo por link, o app envia o mínimo para isso funcionar. A tabela da seção "O que sai do seu aparelho" mostra cada caso.

Responsável pelo tratamento: Samir Marinho, desenvolvedor do SceneVoice, Bahia, Brasil. Contato no fim desta página.

## O que fica só no seu aparelho

Tudo abaixo é guardado no seu PC ou celular e não é enviado para nós:

- Vídeos e áudios que você importa, projetos, roteiros, falas e Dub Packs.
- Suas gravações (takes), mixagens e os vídeos e áudios que você exporta.
- O resultado da transcrição e da separação de voz, feitos por modelos de IA que rodam no próprio aparelho.
- Configurações e o registro de erros do app (no PC, em `%APPDATA%\SceneVoice\logs`).

**Microfone:** usado só quando você grava um take ou testa o microfone.

**Câmera (Android):** usada só para ler o QR code de uma sala. A imagem não é salva nem enviada.

**Galeria e arquivos (Android):** o app lê apenas o vídeo que você escolhe e grava na galeria apenas o que você manda salvar.

**Notificações (Android):** usadas para mostrar o andamento de um trabalho longo, como separar a voz, quando você sai do app.

Para apagar esses dados, apague os projetos no app ou desinstale-o. No Android, "Limpar dados" do app também apaga tudo.

## O que sai do seu aparelho

Cada recurso online envia só o necessário, e só quando você o usa (o contador de online é a única exceção, e não identifica ninguém).

| Recurso | App | Quando | O que vai | Para onde |
| --- | --- | --- | --- | --- |
| Sala Collab | PC | Quando você cria ou entra numa sala | Roteiro e falas, trechos do vídeo e do áudio da cena, takes gravados e o nome que cada participante digita | Direto para o PC de quem criou a sala; pela internet, passa pelo túnel da Cloudflare |
| Achar a sala pelo código | PC | Enquanto a sala está aberta | Código de 6 dígitos, endereço do túnel, endereço do PC na rede local e nome de quem criou a sala. A chave de acesso da sala nunca é enviada | Nosso banco de dados (Supabase) |
| Aviso de sala na rede local | PC | Enquanto a sala está aberta | Código da sala, endereço e nome de quem criou a sala | Outros computadores da mesma rede |
| Sala local | Android | Quando você abre ou entra numa sala no Wi-Fi | O aviso leva título da cena, nome de quem criou e porta; falas e takes vão de celular para celular | Só aparelhos da mesma rede, sem servidor no meio |
| Sala pela internet | Android | Quando você usa a sala pela internet | Falas, takes e o nome de cada participante; os arquivos dos takes ficam guardados enquanto a sala existe | Supabase (canal em tempo real e armazenamento) |
| Contador "dubladores online" | PC | A cada 45 s com o app aberto | Um número aleatório criado a cada abertura do app e o horário, nada que identifique você | Supabase |
| Tradução automática | PC | Só quando você pede a transcrição traduzida | O texto das falas | Google Tradutor e MyMemory |
| Importar vídeo por link | PC e Android | Quando você cola um link | O pedido do vídeo que você indicou, como um navegador faria; nunca pedimos seu login | YouTube, TikTok ou Instagram |
| Baixar modelos de IA | PC e Android | Na primeira vez que o recurso é usado | Só o pedido do arquivo do modelo | GitHub e Hugging Face |
| Atualizações | PC fora da Steam | Ao abrir o app | O pedido do arquivo com a versão mais nova | GitHub |
| Hall da Fama | PC | Quando você abre a tela | Nada seu: o app só baixa a lista pública de apoiadores | Supabase e Buy Me a Coffee |
| Steam | PC pela Steam | Com o app aberto | O aviso de que o app está em uso, como em qualquer jogo | Valve (Steam) |

O que a tabela significa para você:

- **Endereço IP:** toda conexão mostra o IP do seu aparelho ao servidor do outro lado, como em qualquer site. Não guardamos IP nas nossas tabelas; os provedores podem registrá-lo nos registros técnicos deles por tempo limitado.
- **Tradução:** se o seu roteiro é confidencial (por exemplo, material ainda não lançado), não use a tradução automática.
- **Importar por link:** as regras de privacidade de YouTube, TikTok e Instagram valem para o acesso a eles. No Android, a página abre numa janela interna invisível que pode guardar cookies desses sites dentro do app; "Limpar dados" do app apaga esses cookies.
- **Sala Collab:** quem entra na sala recebe as falas, os trechos da cena e os takes dela. Só convide quem você quer que veja esse material.
- **Apoiadores:** se você apoiou o projeto pelo LivePix ou Buy Me a Coffee, o nome e a mensagem que você escreveu ao apoiar podem aparecer no Hall da Fama. Peça e nós tiramos.

## O que não fazemos

- Não mostramos anúncios e não usamos ferramentas de análise de uso, rastreamento ou publicidade.
- Não vendemos, alugamos nem trocamos dados de ninguém.
- Não ouvimos suas gravações e não usamos seus vídeos, takes ou textos para treinar inteligência artificial.
- Não montamos perfil seu nem cruzamos dados entre o app de PC e o de celular.

## Suporte e relatório de erros

O app não envia relatórios de erro sozinho. No PC, o botão de relatório de suporte das Configurações copia um texto para a sua área de transferência, e você decide se manda.

Esse texto traz a versão do app, o sistema operacional, a pasta de dados e as últimas linhas do registro de erros. Os caminhos de pasta podem conter o seu nome de usuário do Windows; confira antes de mandar. Ele não inclui chaves de sala, senhas nem o conteúdo dos seus projetos.

Quando você abre um ticket no nosso servidor do Discord, recebemos o que você escreve e anexa (por exemplo, um print e um e-mail para resposta). Usamos isso só para resolver o seu caso. O Discord tem a própria política de privacidade.

## Com quem os dados passam e por quê

Só usamos os serviços abaixo, e só para fazer funcionar o recurso que você pediu. Alguns têm servidores fora do Brasil, então os dados podem ser processados em outros países (LGPD, art. 33, IX).

| Serviço | Para quê |
| --- | --- |
| Supabase | Achar salas pelo código, sala pela internet do Android, contador de online e lista do Hall da Fama |
| Cloudflare | Túnel que leva a Sala Collab do PC para a internet |
| GitHub e Hugging Face | Download dos modelos de IA e das atualizações |
| Google Tradutor e MyMemory | Tradução automática, só quando você pede |
| Valve (Steam) | Distribuição e atualização da versão da Steam |
| Discord | Atendimento e comunidade, só se você nos procurar lá |

Também podemos ter de entregar dados se uma autoridade exigir por lei ou ordem judicial.

**Base legal (LGPD, art. 7º):** para salas, tradução, importação e downloads, a execução do serviço que você pediu (inciso V). Para o contador de online, a segurança do app e o Hall da Fama, o legítimo interesse em manter o projeto funcionando e reconhecer quem o apoia (inciso IX), sempre com o mínimo de dados.

## Por quanto tempo guardamos

| Dado | Quanto tempo |
| --- | --- |
| Registro da sala (código, endereços, nome de quem criou) | Vale por 12 horas e é apagado em até 2 dias |
| Contador de online (número aleatório e horário) | Conta por 2 minutos e é apagado em até 2 dias |
| Takes da sala pela internet (Android) | Apagados quando quem criou a sala a encerra; o que sobrar (por exemplo, app fechado no meio) é apagado em até 30 dias |
| Nome e mensagem no Hall da Fama | Enquanto o ranking existir, ou até você pedir para sair |
| Conversa de suporte no Discord | O tempo necessário para resolver o caso; peça e apagamos |
| Tudo o que fica no seu aparelho | Até você apagar ou desinstalar o app |

## Seus direitos

Pela LGPD (art. 18), você pode pedir para saber se tratamos dados seus, ver, corrigir ou apagar esses dados, saber com quem foram compartilhados e se opor a um tratamento. Respondemos em até 15 dias.

Como quase tudo fica no seu aparelho, na maioria dos casos basta apagar os projetos ou desinstalar o app. Para o que está nos nossos serviços (por exemplo, seu nome no Hall da Fama), fale conosco pelo contato abaixo. Você também pode reclamar à Autoridade Nacional de Proteção de Dados (ANPD).

## Crianças

O SceneVoice não é feito para crianças menores de 13 anos e não coleta dados de ninguém de propósito. Menores de 18 anos devem usar as salas online com o acompanhamento de um responsável. Se você é responsável e acha que uma criança nos enviou dados, fale conosco e apagamos.

## Segurança

- As conexões com nossos serviços e com o túnel da Sala Collab são criptografadas (HTTPS/TLS) e o certificado do servidor é sempre conferido.
- Toda Sala Collab exige a chave de acesso ou o código de 6 dígitos, com bloqueio depois de tentativas erradas.
- Os arquivos de atualização do PC são conferidos antes de instalar, e o app recusa arquivo com conteúdo diferente do esperado.

Nenhum sistema é 100% seguro. Se percebermos um incidente que afete seus dados, avisaremos pelos nossos canais e à ANPD quando a lei exigir.

## Mudanças nesta política

A data no topo mostra a versão atual. Mudanças importantes serão avisadas no app ou no nosso Discord antes de valer.

## Contato

Samir Marinho, desenvolvedor do SceneVoice

- E-mail: samirdalu267@gmail.com
- Discord: https://discord.gg/xwF7AT67K (abra um ticket)
