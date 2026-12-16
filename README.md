# Modelo de Aprovados — Grupo Talks

Modelo de story (1080×1920) **#Aprovei no TEME com o Talks**, no visual do Portal do Aluno: cores do Brandbook 2025, fonte Plus Jakarta Sans e cartões em vidro fosco, versão escura.

## Abrir

**https://gtalksmkt.github.io/modelo-de-aprovados/**

Funciona direto no navegador, sem instalar nada. A foto escolhida fica só no seu computador: nada é enviado para servidor nenhum.

## Como usar

No painel à esquerda:

1. Escolha **Dra.** ou **Dr.** (o selo muda para APROVADA / APROVADO).
2. Digite o nome (nomes longos diminuem sozinhos para caber).
3. Ajuste a linha de apoio, se quiser.
4. Escolha a foto e ajuste zoom e posição.
5. Marque **Mostrar áreas seguras** para ver o que a interface do Instagram cobre.
6. Clique em **Baixar PNG**.

A luz vermelha do fundo muda de lugar sozinha depois de cada PNG salvo, então cada story sai diferente. Para trocar antes de salvar, use **Sortear outra luz**.

Na legenda, use a hashtag sem espaços: **#AproveiNoTEME**.

## Alterar o modelo

Qualquer mudança enviada para a branch `main` aparece no link em cerca de um minuto. Para testar no computador antes:

```powershell
powershell -ExecutionPolicy Bypass -File serve.ps1
```

e abra `http://localhost:8791`.

## Arquivos

- `index.html` — o modelo e o painel de edição
- `assets/logo-dark.png` — logo Grupo Talks para fundo escuro
- `assets/foto-placeholder.svg` — imagem que aparece até alguém escolher a foto
- `serve.ps1` — servidor local simples (PowerShell, sem instalar nada)
