# Atlas do Deep

Atlas interativo e instalável (PWA) das descobertas de James Nestor em *Deep: Freediving, Renegade Science, and What the Ocean Tells Us About Ourselves* (Houghton Mifflin Harcourt, 2015).

**14 seções. 80 cards de descoberta. 29 citações diretas. 124 KB.** Funciona offline depois da primeira abertura.

## Seções

1. **Zona Fótica** — a casca iluminada e sua importância planetária
2. **Mesopelágica** — crepúsculo, cor azul, camuflagem vermelha
3. **Batipelágica** — bioluminescência, Idabel de Karl Stanley, ooze
4. **Hadal** — xenofióforos, snailfish, arquipélago de mundos isolados
5. **Corpo Humano** — Master Switch, Richet, Scholander, blood shift, Nitsch
6. **Cetáceos** — cachalotes, Schnöller, Norris, visão de raio-X, Prinsloo
7. **Tubarões** — ampolas de Lorenzini, eletrorrecepção, Malpelo
8. **Magnetismo** — magnetita, Tupaia, Guugu Yimithirr, proteína CRY2
9. **Ecolocalização** — FlashSonar, Bushway, Kish, córtex visual em cegos
10. **Bioeletricidade** — raias elétricas, canais de íons, monges Tum-mo
11. **Amas** — tradição feminina de 2.500 anos, "só entre na água"
12. **Origem da Vida** — vents hidrotermais, Corliss, teoria ferro-enxofre
13. **Ancestralidade** — hipótese do macaco aquático, CRY2, ainda somos peixes
14. **Memorial** — Mevoli, Mestre, o custo do freediving competitivo

## Arquivos

Para o deploy, você precisa de **5 arquivos** no repositório:

```
atlas-do-deep/
├── atlas-do-deep.html   (o app — 124 KB)
├── index.html            (redirect, 399 B)
├── manifest.json         (PWA manifest, 579 B)
├── icon-192.png          (ícone 192×192, 13 KB)
└── icon-512.png          (ícone 512×512, 49 KB)
```

O `README.md` é opcional — serve só para documentar o projeto no GitHub.

## Deploy no GitHub + Vercel

### 1. Criar repositório no GitHub

- Crie um novo repositório (pode ser privado ou público)
- Faça upload dos 5 arquivos listados acima mantendo a estrutura plana (todos na raiz)

### 2. Conectar ao Vercel

- Acesse [vercel.com](https://vercel.com) e faça login com sua conta GitHub
- Clique em **Add New → Project**
- Importe o repositório que você acabou de criar
- Em *Framework Preset*, escolha **Other** (é estático puro, sem build)
- Deixe todos os outros campos em branco/padrão
- Clique em **Deploy**

Em menos de um minuto, você terá uma URL HTTPS do tipo `atlas-do-deep.vercel.app`.

### 3. Instalar como app no celular

**Android / Chrome:**
- Abra a URL do Vercel no celular
- Um banner "Instalar como app?" aparecerá automaticamente após 3 segundos
- Toque em **Instalar**
- O ícone do freediver vai pra tela inicial

**iPhone / Safari:**
- Abra a URL do Vercel no Safari
- Toque no botão de **Compartilhar** (caixinha com seta pra cima na barra de baixo)
- Role e toque em **Adicionar à Tela de Início**
- Pronto: ícone do freediver na tela inicial, abre em modo fullscreen

**Importante:** o Vercel fornece HTTPS automaticamente, que é requisito para o PWA funcionar.

## Offline

Depois de aberto uma vez com internet, o app é cacheado completamente pelo service worker e funciona 100% offline — você pode ler tudo sem rede.

## Atualizações

Se quiser atualizar o conteúdo futuramente:
- Edite o arquivo `atlas-do-deep.html` localmente
- Faça commit/push pro GitHub
- O Vercel redeploys automaticamente em ~30 segundos

Para forçar o app a buscar a versão nova (em vez de servir o cache antigo), mude a string `const CACHE='atlas-do-deep-v3'` no final do HTML para `v4`, `v5`, etc.

## Conteúdo

Todo o conteúdo é paráfrase direta do livro de James Nestor, com atribuição explícita. Este atlas é uma ferramenta pessoal de navegação — para a experiência completa, leia o original.
