# pdf-rerender-web-worker

Prova de conceito: gerar PDF com `@react-pdf/renderer` dentro de um **Web Worker**, para a interface continuar respondendo enquanto o documento é montado.

## O problema

O `@react-pdf/renderer` monta o PDF na thread principal. Com documentos grandes, ou quando o PDF precisa ser refeito a cada alteração do usuário, a tela trava enquanto a geração acontece.

## A solução

- A geração do PDF roda num Web Worker (`src/worker/pdfWorker.ts`).
- A comunicação com o worker usa o **Comlink**, então a página chama a função do worker como se fosse uma função assíncrona comum.
- O worker devolve uma URL de objeto (`blob:`), que é exibida num `iframe`.
- O hook `useRenderPDF` encapsula a chamada e expõe `url`, `loading` e `error`.
- A entrada de texto tem *debounce* e o valor passa por `useDeferredValue`, para não disparar uma geração a cada tecla.
- `src/worker/workerShim.js` adapta o ambiente do worker para a biblioteca (`global` e `window` apontando para `self`) e evita erro do React Refresh do Vite em desenvolvimento.

## Como rodar

```bash
yarn
yarn dev
```

Digite um título no campo: o PDF é refeito no worker e aparece ao lado. O botão **Download** baixa o arquivo.

## Limitações

- É um estudo: o documento tem só um título e um texto de exemplo.
- O botão **Download** ainda gera o PDF na thread principal; só a pré-visualização usa o worker.

## Stack

React 18, TypeScript, Vite (SWC), `@react-pdf/renderer`, Comlink.

## Referência

Baseado no artigo [Creating PDF files without slowing down your app](https://dev.to/simonhessel/creating-pdf-files-without-slowing-down-your-app-a42), de Simon Hessel.

Segunda linha de teste do Trigger "pull request aberto" do Prumo.
