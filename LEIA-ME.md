# Meu dia a dia: app Android

Este é o projeto Android do app **Meu dia a dia**. O GitHub transforma estes arquivos no
instalador do app (`MeuDiaADia.apk`) sozinho, de graça, sem você precisar instalar nada no computador.

## Primeira vez (faça no computador)

1. Crie uma conta gratuita em **github.com** com o seu e-mail pessoal.
2. Clique em **New repository** (ou no **+** no alto da página, e depois em **New repository**).
   - Nome: `meu-dia-a-dia`
   - Pode deixar **Private** (privado).
   - Clique em **Create repository**.
3. Na página do repositório novo, clique no link **uploading an existing file**.
4. Descompacte este .zip no computador. Abra a pasta e **arraste tudo o que está dentro dela**
   para a página do GitHub. São as pastas `.github`, `android` e `www` e os arquivos soltos.
   - A pasta `.github` começa com ponto e pode estar escondida:
     no Mac, aperte **Cmd + Shift + .** no Finder; no Windows, ative **Exibir > Itens ocultos**.
5. Desça a página e clique em **Commit changes**.
6. Abra a aba **Actions**. Vai aparecer "Gerar app Android" rodando. Leva de 5 a 10 minutos.
   O símbolo verde ✓ significa que terminou.

### Se a pasta `.github` não subir
Na página do repositório, clique em **Add file > Create new file**, escreva o nome
`.github/workflows/gerar-apk.yml`, cole o conteúdo do arquivo de mesmo nome que está neste
.zip e clique em **Commit changes**.

## Instalar no celular Android

1. No celular, entre em **github.com** com a mesma conta e abra o repositório `meu-dia-a-dia`.
2. Toque em **Releases** e depois em **MeuDiaADia.apk**.
3. Abra o arquivo baixado. O Android vai pedir para **permitir instalar apps desta fonte**: permita.
4. Se aparecer um aviso do Play Protect dizendo que o app não é conhecido, toque em
   **Mais detalhes > Instalar mesmo assim**. O aviso aparece porque o app não veio da Play Store.
5. Ao abrir o app pela primeira vez, ele pede permissão para **notificações**: toque em **Permitir**.

## Notificações

O celular avisa nestes horários, mesmo com o app fechado:

| Horário | Mensagem |
|---|---|
| 8h | Bom dia! Como está sua energia hoje? |
| 13h | Novo bloco: tarde |
| 18h | Novo bloco: noite |
| 21h | Olha quantas coisas você conseguiu fazer hoje. |

Os horários podem ser mudados no app, na aba **Conquistas > Notificações**. Ali também há o botão
**Testar agora**.

Se as notificações atrasarem, abra **Configurações > Apps > Meu dia a dia > Bateria** e escolha
**Sem restrições**. Alguns celulares economizam bateria segurando os avisos.

## Atualizar o app depois

Quando o app tiver uma versão nova, só o arquivo `www/index.html` muda:

1. No GitHub, abra a pasta `www`, clique em **Add file > Upload files** e envie o novo `index.html`.
2. Clique em **Commit changes** e espere a aba **Actions** terminar.
3. No celular, baixe e instale o novo `MeuDiaADia.apk` pela página **Releases**.
   Ele instala por cima do anterior **sem apagar seus dados**.

## Seus dados

Tudo fica guardado só no celular. Use **Conquistas > Salvar backup** de vez em quando.
Se você já usava a versão pelo navegador, salve um backup nela e use **Restaurar backup** no app
para trazer seus pontos.
