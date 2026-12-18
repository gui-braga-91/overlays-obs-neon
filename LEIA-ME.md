# 🎨 Overlays OBS — "Neon Night Drive" (pack original, grátis)

> Alternativa 100% grátis ao pacote **LiveKit** (dz7designer.com, R$ 37,90 Black Friday).
> Design **original** — synthwave/Vice-City-sunset genérico, sem logos ou personagens de ninguém.
> Cobre as mesmas 6 categorias que o produto pago vende.

---

## 📦 O que tem aqui

| Arquivo | Categoria (equivalente LiveKit) | Uso |
|---|---|---|
| `01-abertura.html` | Tela de abertura / "iniciando em breve" | Antes de começar a live |
| `02-pausa.html` | Tela de pausa / "já volto" | Quando for no banheiro, trocar de jogo, etc |
| `03-encerramento.html` | Tela de encerramento | Fim da live |
| `04-reacao.html` | Banner de reação/evento | Fixa no topo durante momentos específicos |
| `05-moldura-webcam.html` | Moldura de webcam | Fica por cima da fonte de câmera o tempo todo |
| `06-transicao.html` | Transição entre cenas | Usar como "Fonte de Cena" na transição do OBS |

Todos usam o tema compartilhado `tema.css` — pra trocar as cores do pack inteiro de uma vez, edite só esse arquivo.

---

## 🔧 Como instalar no OBS (Browser Source)

1. No OBS, na cena desejada: **Fontes** → **+** → **Navegador (Browser Source)**
2. Nome: dá o nome que quiser (ex: "Abertura")
3. Marca **"Arquivo local"**
4. Clica em **Procurar** e seleciona o `.html` desejado (ex: `01-abertura.html`)
5. **Largura:** 1920 · **Altura:** 1080 (ou a resolução da tua transmissão)
6. Marca **"Atualizar navegador quando a cena se tornar ativa"** (importante pra animações reiniciarem)
7. Clica OK

Repete pra cada tela que quiser usar.

### 🎥 Moldura de Webcam (uso especial)
1. Cria a fonte **Dispositivo de Captura de Vídeo** (tua webcam) primeiro
2. Adiciona `05-moldura-webcam.html` como Browser Source **logo acima** dela na lista de fontes (a ordem importa — fontes mais acima ficam por cima visualmente)
3. Redimensiona os dois pra ocuparem a mesma área

### 🔁 Transição (uso especial)
1. Em **Configurações de Transição de Cena** → **+** → **Fonte de Cena/Stinger**
2. Ou simplesmente adiciona `06-transicao.html` como uma fonte temporária por cima de tudo quando for trocar manualmente de cena

---

## 🎨 Customizar as cores

Abre `tema.css` e troca os valores de `:root`:
```css
--roxo: #2d0a4e;      /* fundo escuro */
--roxo-2: #6b2fb3;    /* roxo médio */
--rosa: #ff2e92;      /* destaque principal */
--ciano: #00e5ff;     /* destaque secundário */
--laranja: #ff6b35;   /* acento sunset */
```

Troca os textos direto nos arquivos `.html` (ex: "JÁ VOLTO", "STREAM ENCERRADA", nome do canal, redes sociais).

---

## ⚠️ Limitações vs. o pacote pago

| Recurso | LiveKit (pago) | Esse pack (grátis) |
|---|---|---|
| Qtd. de modelos | 5 modelos × 8 cores | 1 modelo, cores editáveis via CSS |
| Qualidade de animação | Produção profissional, testada em 2.658 clientes | Boa, mas mais simples |
| Painel de chat embutido | Sim | Não incluso (dá pra pedir que eu monte depois) |
| Telas específicas TikTok | Sim | Usa as mesmas 6 (adaptável) |
| Suporte/atualizações | Sim (produto comercial) | Você mesmo edita via Claude |

**Honesto:** se tu quiser qualidade de agência e zero trabalho de ajuste, o LiveKit por R$ 37,90 (pagamento único) ainda é uma opção legítima e barata. Esse pack aqui é pra quem quer **zero custo** e não se importa de ajustar detalhes.

---

## 🚀 Próximos passos possíveis (se quiser)
- [ ] Painel de "chat" overlay (mostra últimas mensagens — precisa de integração com API da plataforma)
- [ ] Barra de alertas de novos inscritos/seguidores (precisa webhook/API)
- [ ] Variação de cores pronta (ex: versão verde, versão vermelha) — só pedir

Ver `[[DOSSIE-SETUP-STREAMING-GTA6]]` · `[[projeto-setup-gamer]]`.
