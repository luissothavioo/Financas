# Finanças: passo a passo

Tempo estimado: 15 a 20 minutos. Tudo no plano gratuito, sem cartão de crédito.
O app usa login por e-mail e senha (só o Luis) e guarda os dados no Firebase (Firestore).

## 1. Criar o projeto no Firebase
1. Entre em https://console.firebase.google.com com sua conta Google.
2. **Criar um projeto**, dê um nome (ex.: financas). Pode desativar o Google Analytics.
3. Mantenha o plano **Spark** (gratuito). Não vincule conta de cobrança.

## 2. Ativar o login e criar o usuário
1. Menu **Authentication** > **Começar** > **E-mail/senha** > ative e salve.
2. Aba **Usuários** > **Adicionar usuário**: informe o e-mail do Luis, **em letras minúsculas**, e uma senha forte.
3. Em **Authentication > Configurações > Ações do usuário**, se existir a opção de ativar o cadastro (sign-up), desmarque. Assim ninguém mais consegue criar conta.

## 3. Criar o banco e as regras de segurança
1. Menu **Firestore Database** > **Criar banco de dados** > escolha um local (ex.: southamerica-east1, São Paulo) > **modo de produção**.
2. Aba **Regras**: apague o conteúdo, cole o do arquivo `firestore.rules` e troque `COLOQUE_AQUI_O_EMAIL_DO_LUIS_EM_MINUSCULAS` pelo mesmo e-mail do passo 2. Clique em **Publicar**.

## 4. Pegar a configuração do app
1. Engrenagem > **Configurações do projeto** > **Seus apps** > ícone **Web `</>`** > registre o app (sem Hosting).
2. Copie os valores do `firebaseConfig` e cole no arquivo `firebase-config.js`, no lugar de cada `COLE_AQUI`.
Esses valores não são secretos. Quem protege os dados são as regras do passo 3.

## 5. Subir para o GitHub
1. Crie uma conta e um repositório novo em https://github.com/new (ex.: financas). No plano gratuito, o GitHub Pages exige repositório **público**. Isso é seguro aqui, porque seus dados ficam no Firebase e não no código.
2. **Add file > Upload files**: arraste **o conteúdo** desta pasta (index.html, sw.js, manifest.webmanifest, os ícones, firebase-config.js já preenchido e o README). Confirme em **Commit changes**.
3. **Settings > Pages > Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, pasta `/ (root)` > **Save**.
4. Em 1 a 2 minutos o site fica em `https://SEU-USUARIO.github.io/financas/`.
5. Se o login reclamar de domínio, adicione `SEU-USUARIO.github.io` em **Authentication > Configurações > Domínios autorizados**.

## 6. Instalar no iPhone
1. Abra o endereço do passo 5 no **Safari** e entre com o e-mail e a senha.
2. Botão de compartilhar > **Adicionar à Tela de Início**.
3. Abra pelo ícone. Ele abre em tela cheia, como um app. Os dados sincronizam sozinhos; offline ele continua funcionando e envia as mudanças quando a conexão voltar.

## 7. Trazer os dados que você já tem
1. No app antigo (o do link do Claude): **Backup dos dados** > **Copiar backup**.
2. No app novo, já logado: **Backup dos dados** > cole o texto > **Restaurar do texto colado**.
3. Pronto: os dados vão para a nuvem.

## Cuidados
- O Firebase gratuito não faz backup automático. Copie o backup para o app Notas de vez em quando.
- Se atualizar o app no GitHub e ele parecer igual, feche e abra de novo o app no iPhone.
- Os dados ficam em um único documento por conta, com limite de cerca de 1 MB. É espaço para anos de lançamentos pessoais.
- Se duas telas editarem ao mesmo tempo, vale a última alteração.
