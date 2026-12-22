<p align="center"><img src="imagens/icone.png" width="96" alt=""></p>
<h1 align="center">Grudaí</h1>
<p align="center">Notas adesivas para Windows que ficam na frente das outras janelas, mesmo quando você clica nelas.<br>Gratuito, feito pela <b>Tech Teach</b>.</p>

<p align="center"><a href="https://github.com/valdickrodrigues07-prog/Grudai/releases/latest/download/Grudai-Instalador.exe"><b>⬇ Baixar o Grudaí</b></a></p>

![Três notas do Grudaí: texto, lista de tarefas e clique atravessado](imagens/notas.png)

## O que ele faz

- **Fixa na tela:** clique no alfinete e a nota trava no lugar, sempre visível.
- **Clique atravessa:** a nota fica à vista, mas o mouse usa a janela que está atrás.
- **Lista de tarefas:** cada linha vira um item para marcar.
- **Do seu jeito:** 6 cores, transparência e qualquer tamanho.
- **Salva sozinho:** as notas voltam como estavam e ficam só no seu computador.

## Como instalar

Funciona no Windows 10 (versão 1809 ou mais nova) e no Windows 11, em 64 bits. Não precisa ser administrador.

1. [Baixe o **Grudai-Instalador.exe**](https://github.com/valdickrodrigues07-prog/Grudai/releases/latest/download/Grudai-Instalador.exe).
2. Abra o arquivo baixado.
3. Clique em **Avançar** até **Instalar**. Se quiser, marque a opção de abrir junto com o Windows.
4. Clique em **Concluir**. Sua primeira nota aparece na tela.

![Tela inicial do instalador](imagens/instalador.png)

### O Windows mostrou um aviso?

O instalador ainda não tem assinatura digital, que é paga. Por isso o Windows pode mostrar "O Windows protegeu o computador". Se você baixou desta página, clique em **Mais informações** e depois em **Executar assim mesmo**.

Para conferir se o arquivo é o original, compare o código SHA-256 dele com o que está na [página da versão](https://github.com/valdickrodrigues07-prog/Grudai/releases/latest). No PowerShell, na pasta do download:

```powershell
Get-FileHash .\Grudai-Instalador.exe
```

## Como usar

| Para | Faça |
| --- | --- |
| Mover | Arraste a barra de cima |
| Mudar o tamanho | Puxe uma borda. Com a nota fixada, use a direita ou a de baixo |
| Fixar ou soltar | Clique no alfinete |
| Deixar o clique atravessar | Clique no cursor; clique nele de novo para desativar |
| Mudar cor e transparência, ou excluir | Clique nos três pontos |
| Mostrar as notas ocultas | Clique no ícone do Grudaí, perto do relógio |
| Sair | Clique com o botão direito no mesmo ícone |

Jogos em tela cheia exclusiva e outros programas "sempre na frente" podem cobrir as notas.

**Desinstalar:** Configurações do Windows > Aplicativos > Grudaí. Suas notas continuam em `%APPDATA%\Grudai`; apague essa pasta se não quiser guardá-las.

## Quem fez

O Grudaí foi criado por **Valdick Rodrigues**, fundador da **Tech Teach**, um projeto de tecnologia e educação de São Paulo.

- Instagram: [@teach_teach07](https://www.instagram.com/teach_teach07/)
- LinkedIn: [Valdick Rodrigues](https://www.linkedin.com/in/valdick-rodrigues-490a48369/)
- Site: [Tech Teach](https://valdickrodrigues07-prog.github.io/TechTeach/)

Encontrou um problema ou tem uma ideia? [Conte aqui](https://github.com/valdickrodrigues07-prog/Grudai/issues).

## Licença

Uso gratuito, conforme a [LICENCA.txt](LICENCA.txt). O programa usa Qt e PySide6 sob a LGPL v3; os textos das licenças são instalados junto, na pasta `licencas`.
