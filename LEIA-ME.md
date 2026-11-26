# App "Gastos": como publicar e instalar

O app tem 6 arquivos: `index.html`, `manifest.webmanifest`, `sw.js` e 3 ícones. Ele roda sozinho, sem precisar do Claude nem de conta, e funciona offline. **Os dados ficam só no celular da sua mãe.**

## 1. Publicar de graça no GitHub Pages (uma vez só, uns 10 min)

1. Crie uma conta em **github.com**. Dá para fazer pelo navegador do computador.
2. Clique em **New repository**. Use o nome `gastos`, marque **Public** e clique em **Create repository**.
3. Na tela seguinte, clique em **uploading an existing file**, arraste os 6 arquivos desta pasta (sem a pasta, só os arquivos) e clique em **Commit changes**.
4. Vá em **Settings → Pages**. Em *Branch*, escolha `main` e `/ (root)` e clique em **Save**.
5. Depois de 1 ou 2 minutos aparece o endereço: `https://SEU-USUARIO.github.io/gastos/`.

> O endereço é público, mas **não tem nenhum dado** nele. Os gastos ficam guardados só no celular de quem usa.

## 2. Instalar no celular dela (Android)

1. Abra o endereço no **Chrome**.
2. Toque nos três pontinhos e depois em **Instalar app** (ou "Adicionar à tela inicial") → **Instalar**.
3. O ícone **Gastos** aparece na gaveta de apps. O app abre em tela cheia, sem barra de navegador, e funciona sem internet.

## 3. (Opcional) Gerar um APK de verdade

1. Abra **pwabuilder.com** e cole o endereço do passo 1.
2. Clique em **Package for stores** → **Android** → **Generate**.
3. Baixe o `.apk` e instale no celular dela. O Android vai pedir para permitir a instalação de "fontes desconhecidas".

Na prática o resultado é o mesmo do passo 2. O APK só serve se você quiser um arquivo para instalar.

## 4. Uso semanal

- **Extrato:** no app ou site do banco, exporte o extrato em **OFX** ou **CSV**. Na fatura do cartão, procure "exportar" ou "baixar CSV". Depois, no app Gastos, toque em **Escolher extrato ou fatura**. Pode mandar o mês inteiro toda semana, porque os lançamentos repetidos são ignorados.
- **Renda:** todo mês, digite o valor líquido no bloco **Renda do mês**.
- **Confirmar gastos:** o que o app não reconhecer aparece em amarelo para ela escolher a categoria. Depois de confirmada, a loja passa a ser reconhecida sozinha.
- **Contas fixas:** suba extratos antigos (3 a 6 meses). O app sugere o que se repete e ela confirma na aba **Contas fixas**.

## 5. Backup (importante)

Se ela limpar os dados do Chrome, desinstalar o app ou trocar de celular, os dados se perdem. Uma vez por mês, ela deve ir em **Ajustes → Baixar backup** e mandar o arquivo para o WhatsApp ou o Drive. O app avisa quando passar de 30 dias sem backup. Para recuperar os dados, use **Restaurar backup**.

## Atualizar o app

Se eu fizer mudanças, basta subir o `index.html` novo no mesmo repositório (Add file → Upload files). O celular dela recebe a atualização na próxima vez que abrir o app com internet, e os dados dela são mantidos.
