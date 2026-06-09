# Como depurar no JetBrains Rider

Este projeto e um app Windows Forms em C#/.NET 8. Ele inicia como app de bandeja, entao uma janela grande nao aparece automaticamente quando voce roda o Debug.

## 1. Abrir o projeto

1. Abra o JetBrains Rider.
2. Clique em `Open`.
3. Selecione este arquivo:

```text
C:\Users\pctat\Documents\Codex\2026-06-01\files-mentioned-by-the-user-readme\outputs\CloudBoostWindows-Rider\CloudBoostWindows.sln
```

4. Aguarde o Rider terminar o restore/indexacao.

## 2. Conferir o projeto de inicializacao

1. No painel `Solution`, localize:

```text
src\CloudBoost.Windows.App\CloudBoost.Windows.App.csproj
```

2. Clique com o botao direito em `CloudBoost.Windows.App`.
3. Selecione `Set as Startup Project`, se essa opcao aparecer.

O projeto correto para rodar e:

```text
CloudBoost.Windows.App
```

Nao use `CloudBoost.Windows.Core` como projeto inicial, pois ele e apenas uma biblioteca.

## 3. Criar/selecionar configuracao de Debug

No topo do Rider, na area de Run/Debug:

1. Selecione `CloudBoost.Windows.App`.
2. Framework: `net8.0-windows`.
3. Configuration: `Debug`.

Se nao existir configuracao:

1. Clique em `Add Configuration`.
2. Escolha `.NET Project`.
3. Project: `CloudBoost.Windows.App`.
4. Target framework: `net8.0-windows`.
5. Configuration: `Debug`.
6. Salve.

## 4. Iniciar o Debug

1. Clique no icone de inseto/Debug ou pressione `Shift + F9`.
2. O app pode parecer que "nao abriu", mas ele fica na bandeja do Windows.
3. Olhe perto do relogio do Windows.
4. Se nao aparecer, clique na seta `^` de icones ocultos.
5. Procure pelo icone com escudo chamado `CloudBoost Windows`.

## 5. Abrir o monitor do app

1. Clique com o botao direito no icone `CloudBoost Windows` na bandeja.
2. Clique em `Abrir monitor`.
3. A janela `CloudBoost Windows Monitor` deve aparecer.

Tambem e possivel dar duplo clique no icone da bandeja.

## 6. Testar um perfil

1. Clique com o botao direito no icone da bandeja.
2. Escolha, por exemplo:

```text
Ativar: Manual Boost
```

3. Abra o monitor.
4. Confira:
   - Estado: `Running`
   - Perfil: `Manual Boost`
   - Rede: resultado do ping
   - Acoes aplicadas

## 7. Encerrar o boost

1. Clique com o botao direito no icone da bandeja.
2. Clique em `Desativar Boost`.
3. Para fechar o app, clique em `Sair`.

## 8. Onde colocar breakpoints

Pontos uteis para depurar:

```text
src\CloudBoost.Windows.App\TrayApplicationContext.cs
```

Metodos:

```text
StartBoostAsync
StopBoostAsync
ShowStatus
UpdateUi
```

Motor principal:

```text
src\CloudBoost.Windows.Core\BoostSessionManager.cs
```

Metodos:

```text
StartAsync
StopAsync
RefreshDiagnosticsAsync
GetSnapshot
```

## 9. Comando alternativo pelo terminal

Na pasta do projeto, rode:

```powershell
dotnet run --project .\src\CloudBoost.Windows.App\CloudBoost.Windows.App.csproj
```

Se compilar e nao aparecer janela, confira a bandeja do Windows.

## 10. Observacao importante

Algumas acoes podem ter efeito limitado sem permissao de administrador, principalmente prioridade de processos protegidos ou operacoes do sistema. Para depurar a primeira versao, rode primeiro sem administrador e teste com `Manual Boost`.
