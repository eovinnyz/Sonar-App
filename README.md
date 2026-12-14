# Sonar — versão 1.27.7.7

Player de música estilo Spotify feito para o grupo de amigos. Roda no navegador (PC e celular), pode ser instalado como app (PWA) e tem uma versão Android em `sonar-android`.

## Arquivos desta pasta
| Arquivo | Para que serve |
|---|---|
| `index.html` | Estrutura da página. Os links de `style.css` e `script.js` levam `?v=versão` para o navegador não usar arquivo antigo |
| `style.css` | Todo o visual |
| `script.js` | Toda a lógica do app |
| `config.exemplo.js` | Modelo em branco. **O `config.js` do seu repositório não vem no zip e nunca deve ser sobrescrito**: ele guarda os IDs do Drive e as chaves do Supabase. Só use o modelo na primeira instalação, renomeando para `config.js` |
| `404.html` | Faz os endereços por página funcionarem no GitHub Pages (`/seguindo`, `/artistas/nome`…) |
| `sw.js`, `manifest.webmanifest` | Instalação como app (PWA) |
| `assets/` | Logo e ícones |
| `supabase-perfis.sql` | **Rodar uma vez no Supabase.** Guarda as playlists e o perfil de cada conta na nuvem, para aparecerem em todos os aparelhos |
| `supabase-dispositivos.sql` | **Rodar uma vez no Supabase.** Cria as tabelas `devices` e `dcmd`: limite de 3 dispositivos por conta e o "Ouça em outro dispositivo". Sem ele não há limite nem controle entre aparelhos |
| `supabase-sessoes.sql` | Antigo (sessão única). Não é mais usado a partir da 1.25.0 |
| `supabase-plays.sql` | Cria o contador de reproduções de todos os aparelhos (rodar uma vez) |
| `.nojekyll` | Manda o GitHub Pages publicar os arquivos como estão |

## Se o biblioteca.json sumir do Drive
1. Abra drive.google.com/drive/trash, procure `biblioteca.json` e use **Restaurar**: o ID continua o mesmo e nada mais precisa mudar.
2. Se foi apagado de vez, na conta do admin vá em Conta → Google Drive → **Restaurar biblioteca** (usa a cópia automática deste aparelho ou um arquivo baixado antes). Depois copie o novo `catalogId` mostrado na tela para o seu `config.js`.
3. Dica: de vez em quando use **Baixar backup** e guarde o arquivo.

## Como publicar (GitHub Pages)
1. Baixe o `sonar-github.zip` e **extraia** (o GitHub não abre zip).
2. No repositório, use **Add file → Upload files** e arraste **os arquivos de dentro da pasta** (não a pasta `sonar-github`), incluindo `404.html` e a pasta `assets`.
3. Se você já tem um `config.js` com as suas chaves, **não substitua** pelo do zip.
4. **Commit changes**, espere 1 a 2 minutos e abra o site com **Ctrl+F5**.
5. Confira a versão em Configurações. Se aparecer a antiga, limpe o cache (no app Android: Configurações do Android → Apps → Sonar → Armazenamento → Limpar cache).

## Configuração
- **Dispositivos (Supabase):** rode `supabase-dispositivos.sql` no SQL Editor. O app lista os outros aparelhos logados na conta, deixa um controlar o outro e limita a 3 por vez (o 4º desconecta o mais antigo, se você confirmar).
- **Google Drive:** guarda músicas, capas e fotos. Só o admin envia. Siga os passos em Conta → Google Drive e cole `catalogId` e `folderId` no `config.js`.
- **Supabase (grátis):** usado para sessão única por conta e para contar reproduções de todos os aparelhos. Coloque `supaUrl` e `supaKey` (chave publishable/anon, nunca a service_role) no `config.js` e rode os dois arquivos `.sql`.
- **Gêneros:** por padrão aparecem os gêneros que você digitar no upload. Para fixar uma lista, adicione `generos:['Trap','Sertanejo',...]` no `config.js`.

## O que o app tem hoje
- **Início, Buscar, Descubra, Biblioteca, Seguindo.** Descubra traz SonarTapes, recomendados, "Parecido com…", Tops (10, 20, 50 e 100), artistas e gêneros. Toda prateleira que passa da tela ganha **Ver tudo**.
- **SonarTapes:** mixes gerados pelo app (de um artista, de artistas parceiros, mais tocadas…) com 2h40 a 3h30 de música e capa com as fotos dos artistas. "Sortear de novo" cria outra.
- **Páginas de álbum, playlist, Top, SonarTape e gênero** em tela cheia no celular e no painel do meio no PC, com "Mais de…" e "Você também pode gostar".
- **Álbum:** sem capa nas faixas, data de lançamento editável, © e ℗ seguindo essa data, créditos por faixa (artista principal, participações e créditos extras).
- **Vários artistas principais** por faixa, separados por vírgula; cada um abre o perfil.
- **Player:** aleatório (liga/desliga), repetir (desligado, tudo ou uma faixa), fila (botão direito ou menu da música), transição gradual de 0 a 12 s, reprodução sem pausas, Automix, Autoplay, áudio mono, tela cheia, letra sincronizada, Media Session (notificação, tela de bloqueio e Bluetooth).
- **Menu da música:** compartilhar, adicionar à playlist, remover desta playlist, tenho/não tenho interesse, adicionar à fila, tocar a seguir, abrir a fila, ir para o álbum ou artista (e, para o admin, editar, trocar capa e remover).
- **Interesses:** "Não tenho interesse" tira o gênero daquela faixa das recomendações, das SonarTapes e do Autoplay; "Tenho interesse" passa a priorizar. Tudo pode ser desfeito na página Seguindo, em "Seus interesses".
- **Favoritos:** é uma playlist como as outras; para guardar uma faixa use **Adicionar à playlist**. O **✓ verde** ao lado dos três pontos mostra que a faixa já está em favoritos ou em alguma playlist. Tocar nele abre a lista de playlists para tirar ou salvar em outra.
- **Playlists:** capa própria salva só no aparelho de cada pessoa.
- **Admin:** upload com gênero, copyright e data por álbum; painel de edição por faixa (título, artistas, gênero, participações, créditos, letra) e **Excluir álbum**.
- **Aparência:** Grafite, Preto OLED, Branco e Custom (duas cores de gradiente), botão de gradiente da cor de destaque e tamanho de cada painel no PC.
- **Notificações:** músicas novas e álbuns de quem você segue (sino e aviso do aparelho). Sem e-mail.

## Endereços das páginas
`/inicio` · `/buscar` · `/seguindo` · `/biblioteca` · `/biblioteca/nome-da-playlist` · `/descubra` · `/descubra/recs` · `/top-10` · `/top-50` · `/artistas/nome` · `/album/nome` · `/generos/nome` · `/conta` · `/conta/configuracoes/aparencia`

## App Android (`sonar-android`)
Projeto Kotlin que abre o site e liga notificação de mídia, Bluetooth e notificações de novidades. Compile no Android Studio (instruções em `LEIA-ME.md`). Refaça o APK sempre que a pasta mudar. O aviso de novidades chega com o app aberto ou em segundo plano; com o app fechado não chega, porque isso exigiria um servidor de notificações.

## Histórico das mudanças principais
- **1.27.7.7** — No app do Android a barra de navegação sobe para a posição boa (acima da barra de gestos) e continua fixa; o vão entre o mini player e a barra ficou menor.
- **1.27.7.6** — A faixa desfocada do topo do player em tela cheia saiu. A alça da gaveta desceu até a altura do "Tocando do álbum", então nada fica no topo. O cartão "Próximas" aparece um pouco embaixo da tela, sem vão vazio. A barra de navegação do celular fica sempre na mesma posição, com ou sem música.
- **1.27.7.5** — A barra de cima do player (ao descer a tela cheia) voltou ao visual de antes. A barra de navegação do celular ficou fixa: acabaram as animações que a faziam descer ou subir ao aparecer o mini player. O player em tela cheia começa um pouco mais abaixo, com uma faixa desfocada no topo (cor da capa) para o conteúdo não passar por trás do relógio.
- **1.27.7.4** — No app do Android o conteúdo começa na mesma altura dos outros apps (Spotify); barra do player de cima segue o fundo desfocado da capa; botões de embaralhar, anterior, próxima e repetir maiores e com o desenho do Spotify; barra de navegação com a largura do Instagram e que desce um pouco quando nada está tocando, voltando ao lugar quando o mini player aparece.
- **1.27.7.3** — A faixa do topo (e o espaço extra do relógio) agora só existe no app do Android. No site, no Chrome do celular e no PC nada muda.
- **1.27.7.2** — O app do Android (APK) agora também começa abaixo do relógio: a correção vale mesmo sem recompilar o APK, porque o app carrega o site. No APK novo, a altura exata da barra de status vem do próprio Android.
- **1.27.7.1** — Nada mais passa por trás do relógio no celular (início, configurações, SongTree, player e letra começam abaixo da barra de status); player em tela cheia com as proporções do Spotify (capa grande, controles e botões no mesmo desenho); botão de salvar fica na cor de destaque quando a música está numa playlist; player de cima segue a cor de destaque; capa das SonarTapes com cantos arredondados e fotos inteiras; o teclado não esconde mais o "Salvar em" ao nomear uma playlist.
- **1.27.7** — Loading novo (símbolo roxo). **Biblioteca:** no PC virou o painel "Sua Biblioteca" na lateral esquerda (+ para criar, Favoritos fixo, lista de playlists); no celular é uma lista com play e ⋯ e chips Playlists, Músicas, Álbuns e Artistas. Criar playlist abre um menu com nome e capa, a playlist pode começar vazia e mostra recomendações para adicionar. **Correções:** configurações fecham ao clicar fora no PC; a Fila no PC abre por cima do painel direito (com Tocado recentemente); o + de adicionar à playlist fica à esquerda do player e abre sem animação; sem arrasto para os lados no celular; player em tela cheia ocupa a tela toda (Próximas, SongTree e Letra só ao descer); barra de tempo fina com a cor de destaque (player e letra); sem player de cima atrapalhando a letra; Favoritos no lugar de Músicas Curtidas; teclado não abre sozinho no Buscar do celular; novas seções no início (Feito para você, Parecido com, Suas músicas estão com saudade) e ícones dos destaques; participações aparecem como faixas soltas na discografia; menu ⋯ do álbum igual ao das faixas; conteúdo do celular começa abaixo da barra de status.
- **1.27.6** — Correções: botão de play dos destaques, prateleiras sem corte na esquerda (PC volta ao Shift + rolagem e ganha "Mostrar tudo"), cor antiga do Seguir, ver perfil ao clicar na foto do artista, letra em tela cheia com a página rolada, início mais abaixo, painel Tocando agora do PC no formato do Spotify (sem recarregar sozinho), player de cima só no tela cheia, barra de navegação seguindo a cor de destaque, "Abrir fila" branco, bolinha da SongTree com foto dos participantes. Novidades: vários destaques no início, voltar e avançar no PC, dicas ao passar o mouse, menu ⋯ do álbum, busca que aceita acento, abreviação e erro de digitação, colaboradores contam nas discografias e mais ouvidas, reproduções da SongTree usam o total do Supabase, ícone de caixa de som no lugar do Bluetooth, playlists na nuvem, e upload e edição de álbum em abas (Informações, Faixas, Letras, Artistas e colaboradores).
- **1.27.5** — **Início e Pesquisar 2.0:** atalhos das 8 últimas playlists/álbuns ouvidos e "Novo lançamento de" (só de artista que você segue) no lugar do banner; no celular o Descubra foi para o Buscar, com 6 estilos de música; no PC, buscas recentes ao clicar na busca e resultados com chips, melhor resultado e lista única; o X da busca agora apaga o texto. **Sliders** no lugar do "Ver tudo" (no PC dá para rolar com o mouse). **Celular:** barra de navegação flutuante estilo Instagram com o mini player em cima, tela infinita (precisa do APK novo), fundo dos álbuns e playlists sem faixa preta, player em tela cheia com Próximas, SongTree e deslizar a capa para trocar de faixa, letra que não volta ao início ao mexer na fila. **SongTree (Beta):** contribuidores de cada música (artista, feats e créditos), página Explorar, página de cada pessoa com colaboradores e músicas mais ouvidas, e participações/produções passam a contar na discografia e nas reproduções. Avisos de download e erros do Drive vão para as notificações (somem em 1 minuto, menos os erros do Drive). A origem da música deixou de mudar sozinha. Nomes longos rolam de lado a cada 1 minuto.
- **1.27.0** — Cor de destaque **Sonar** (gradiente roxo e rosa da logo) como padrão e opção **Cor da capa** (muda com a música); nova página **Exibição** nas configurações (estilo dos painéis **Painéis** ou **Slim**, tamanho do conteúdo e modo desktop); larguras dos painéis e barra do player no estilo do Spotify; **Adicionar à playlist** abre uma janelinha ao lado do menu (PC) ou sobe do player; botão de **microfone** no player do PC e ícone de ampliar no celular para ver a **letra em tela cheia** (capa com show de luzes enquanto toca); o player mostra **de onde a música está tocando** (álbum, playlist, SonarTape, Top...) e abre essa página ao clicar; **SonarTapes fixas**, com várias variações e mixes por gênero (use "Sortear de novo" para trocar).
- **1.26.0** — Player em tela cheia no celular no estilo do Spotify (play branco, botão de salvar em círculo, ícones de conectar, compartilhar e fila embaixo, nome do artista que rola quando é longo); **Mixar** passa a valer para a lista que está tocando mesmo se for ligado depois, e abre num painel no centro com botão OK; o painel **Conectar** abre ao lado do botão; sair da conta agora recarrega o app e sempre volta para o login; **backup da biblioteca** (cópia automática neste aparelho, botões Baixar backup e Restaurar biblioteca na página Google Drive do admin) e confirmação antes de criar uma biblioteca nova.
- **1.25.2** — Login do admin no Google: se a biblioteca não for encontrada com a permissão padrão (acontece quando os arquivos foram criados por outro projeto/credencial do Google), o app pede a permissão completa do Drive uma vez e tenta de novo; a mensagem de erro agora mostra o motivo real.
- **1.25.1** — Admin: o botão "Conectar ao Drive" agora procura a biblioteca que já existe no seu Drive e a recupera (juntando as músicas se houver mais de uma) em vez de criar uma pasta nova vazia; o `config.js` deixou de vir no zip para não apagar seus IDs.
- **1.25.0** — **Conectar** (botão de Bluetooth do player): painel no estilo do app, ao lado do mouse no PC e por baixo no celular, com "Ouça em outro dispositivo" (controla o PC pelo celular e vice-versa: tocar, pausar, próxima, escolher música e posição), e "Fones e caixas" (o nome do fone ou do aparelho conectado aparece no player no lugar do artista); até **3 dispositivos** por conta ao mesmo tempo; botão **Mixar** nas playlists e SonarTapes (liga/desliga, estilos Auto, Fade, Rise, Overlap e Blend, duração de 2 a 12 s); corrigido o bug que pulava faixas no fim da música (a troca era disparada duas vezes).
- **1.24.0** — Novo menu da faixa no estilo do Spotify (ícones de contorno, Compartilhar, Remover desta playlist, Abrir a fila); no celular o menu abre por baixo e pode ser puxado para tela cheia, descer ao meio ou fechar; **Tenho interesse / Não tenho interesse** que ajustam as recomendações; "Seguindo" com os lançamentos de cada artista (até 5) e a lista de interesses; painel "Salvar em" com capas; o botão de curtir saiu (Favoritos agora é uma playlist como as outras); seguir artista não mostra mais aviso embaixo (conta no sino); playlists vazias abrem; **Excluir álbum** do painel de edição corrigido.
- **1.23.1** — Menu da música novo (botão direito e ⋯ no PC abrem ao lado do mouse; no celular abre por baixo), com ícones ao lado do texto e no mesmo visual do app; "Seguindo" no celular virou uma página como a Biblioteca.
- **1.23.0** — ✓ de "salva em…" com painel de playlists; aleatório liga/desliga; repetir em 3 modos; botão tocar das páginas acompanha o player; "Ver tudo" em todas as prateleiras; data de lançamento por álbum (e © ℗ seguem a data); capas do Top corrigidas no celular; nomes de artista menos sensíveis ao toque no celular; "Rádio" virou SonarTape.
- **1.22.0** — Tops (10 a 100); SonarTapes por duração; páginas novas de Top, SonarTape e gênero; "Mais de…" e "Você também pode gostar".
- **1.21.x** — Rádios (depois unificadas nas SonarTapes); notificações; Reprodução (Autoplay, mono, transição gradual); créditos da faixa; vários artistas principais; Novos lançamentos por artista (até 5 faixas); correção do cache de estilos.
- **1.20.x** — Novo desktop (barra lateral, painel Tocando agora, colunas ajustáveis, tamanho por painel); fila; gêneros; URLs por página; painel de edição do álbum.
- **1.19.x** — Novo visual do início e do perfil do artista; fundos Grafite, OLED, Branco, Gradiente e Custom.
- **1.18.x** — Cache local de capas e músicas; sessão única por conta (Supabase); Media Session; app Android.

## Limitações conhecidas
- O login do Google (upload) não funciona dentro do app Android; o admin envia pelo Chrome.
- Capas de playlist e preferências de aparência ficam só no aparelho.
- O Drive tem limite de download por arquivo; o app baixa cada música uma vez por aparelho.
