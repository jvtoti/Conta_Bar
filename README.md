# Meta 50k – Desafio dos Quadradinhos

App (PWA) para juntar **R$ 50.000 até 2027**, no mesmo método do vídeo "Como juntar R$ 50.000 em 2027":
uma tabela de 10 × 10 quadradinhos com os valores de **R$ 10 a R$ 1.000** (de 10 em 10).
Cada vez que você guarda um daqueles valores, marca o quadradinho com um X.
Os 100 quadradinhos somam **R$ 50.500**.

## O que o app faz
- Grade 10×10 igual à do caderno: toque para marcar com X (toque de novo para desmarcar).
- 🎲 **Sortear**: escolhe um quadradinho ainda livre para você guardar.
- Resumo: quanto já guardou, quanto falta, % concluído e **quanto guardar por mês/semana** para chegar no prazo.
- **Depósitos extras** e **retiradas** fora da grade, com histórico.
- **Escolha sua meta**: digite quanto quer juntar e em quantos quadradinhos; o app monta os valores (crescentes, redondos) somando exatamente a meta.
- Backup (exportar/importar arquivo .json).
- Funciona **offline** e pode ser instalado na tela inicial (Android e iPhone).
- Os dados ficam salvos só no próprio celular (localStorage), nada vai para servidor.

## Como usar no celular
1. Publique a pasta (GitHub Pages, Vercel, Netlify… qualquer hospedagem estática com HTTPS).
2. Abra o link no celular.
3. **Android (Chrome):** menu ⋮ → *Instalar app*. **iPhone (Safari):** Compartilhar → *Adicionar à Tela de Início*.

## Arquivos
- `index.html` – o app inteiro (HTML + CSS + JS, sem dependências)
- `manifest.webmanifest` – dados para instalar como app
- `sw.js` – service worker (modo offline)
- `icons/` – ícones
