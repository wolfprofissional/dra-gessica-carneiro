# Mapa de Tags · Site Dra. Géssica Carneiro

Todo botão de conversão do site envia ao `dataLayer` o mesmo formato:

```js
{ event: 'clique_whatsapp', procedimento: 'endolaser', posicao: 'hero',
  texto_botao: 'Agendar avaliação de Endolaser', id_botao: 'wpp-hero-endolaser', pagina: '/endolaser.html' }
```

**Como testar:** abra o site com `?debug_tags=1` no fim da URL (ex.: `seusite.com.br/?debug_tags=1`) e veja cada evento no console (F12). Ou use o modo Visualizar do GTM.

## Configuração no Google Tag Manager (cerca de 10 minutos)

1. **Instalar:** no `index.html` e no `endolaser.html`, troque `GTM-XXXXXXX` (aparece 2x em cada arquivo) pelo ID do seu contêiner.
2. **Variáveis** → Nova → *Variável da camada de dados*: crie `procedimento`, `posicao`, `texto_botao`, `id_botao` e `pagina`.
3. **Acionadores** → *Evento personalizado*:
   - `clique_whatsapp` (conversão principal)
   - `lead_clube` e `lead_vale_presente` (ou um só, com regex: `lead_clube|lead_vale_presente`)
   - opcionais: `clique_instagram`, `clique_telefone`, `clique_como_chegar`, `scroll_75`, `visualizacao_procedimento`
4. **Tags GA4:** *Evento do Google Analytics*, com o nome do evento `{{Event}}` e os parâmetros procedimento, posicao, texto_botao, id_botao. Marque `clique_whatsapp`, `lead_clube` e `lead_vale_presente` como **eventos principais (conversões)** no GA4.
5. **Pixel da Meta:** o site já chama `fbq('track','Contact')` no WhatsApp e `fbq('track','Lead')` nos formulários, **desde que o Pixel base esteja instalado** (tag HTML do Pixel no GTM, acionada em All Pages). Não crie outra tag de Contact, senão o evento conta em dobro. Se preferir controlar tudo pelo GTM, apague o bloco "Pixel da Meta" no script do site.
6. **Google Ads:** crie a conversão "WhatsApp" e acione com `clique_whatsapp`. Se quiser, use `{{procedimento}}` como rótulo.
7. **Consentimento (LGPD):** o site já usa o Consent Mode v2 (tudo negado até a pessoa clicar em "Aceitar"). Nas tags do Pixel, ative em *Configurações de consentimento* a exigência de `ad_storage`.

⚠️ Não use acionadores genéricos de "Clique – Apenas links" para o WhatsApp: os eventos personalizados já cobrem tudo, sem duplicar.

## Rastreamento no próprio WhatsApp
Toda mensagem chega com um código no final, por exemplo `[site-endolaser-hero | meta/natal]` = procedimento · botão · utm_source/utm_campaign do anúncio. Use UTMs nos links dos anúncios (`?utm_source=meta&utm_campaign=natal`) para saber qual campanha trouxe cada lead.

## Trocar número ou mensagens
Tudo fica no bloco `GC_CONFIG`, no início do script de cada página.

## Todos os elementos rastreados (39)
| Página | ID do botão | Evento | Procedimento | Posição | Texto | Tipo |
|---|---|---|---|---|---|---|
| index.html | `ig-topo-geral` | `clique_instagram` | geral | topo | @dragessicacarneiroestetica | botão/link |
| index.html | `wpp-header-geral` | `clique_whatsapp` | geral | header | Agendar avaliação | botão/link |
| index.html | `wpp-hero-geral` | `clique_whatsapp` | geral | hero | Agendar minha avaliação | botão/link |
| index.html | `wpp-destaque-endolaser` | `clique_whatsapp` | endolaser | destaque | Quero avaliar o Endolaser | botão/link |
| index.html | `wpp-card-harmonizacao-facial` | `clique_whatsapp` | harmonizacao-facial | card | Quero saber mais | botão/link |
| index.html | `wpp-card-botox` | `clique_whatsapp` | botox | card | Quero saber mais | botão/link |
| index.html | `wpp-card-preenchimento-labial` | `clique_whatsapp` | preenchimento-labial | card | Quero saber mais | botão/link |
| index.html | `wpp-card-ultrassom-microfocado` | `clique_whatsapp` | ultrassom-microfocado | card | Quero saber mais | botão/link |
| index.html | `wpp-card-lavieen` | `clique_whatsapp` | lavieen | card | Quero saber mais | botão/link |
| index.html | `wpp-card-limpeza-de-pele` | `clique_whatsapp` | limpeza-de-pele | card | Quero saber mais | botão/link |
| index.html | `wpp-card-combo-crio-cavitacao` | `clique_whatsapp` | combo-crio-cavitacao | card | Quero saber mais | botão/link |
| index.html | `wpp-card-criofrequencia` | `clique_whatsapp` | criofrequencia | card | Quero saber mais | botão/link |
| index.html | `wpp-card-cavitacao` | `clique_whatsapp` | cavitacao | card | Quero saber mais | botão/link |
| index.html | `wpp-card-drenagem-linfatica` | `clique_whatsapp` | drenagem-linfatica | card | Quero saber mais | botão/link |
| index.html | `wpp-card-massagem-relaxante` | `clique_whatsapp` | massagem-relaxante | card | Quero saber mais | botão/link |
| index.html | `wpp-tecnologia-lavieen` | `clique_whatsapp` | lavieen | tecnologia | Agendar Lavieen | botão/link |
| index.html | `wpp-tecnologia-ultrassom-microfocado` | `clique_whatsapp` | ultrassom-microfocado | tecnologia | Agendar Ultrassom | botão/link |
| index.html | `wpp-como-funciona-geral` | `clique_whatsapp` | geral | como-funciona | Começar pela avaliação | botão/link |
| index.html | `form-clubes-clube-botox` | `lead_clube` | clube-botox | clubes | Entrar na lista de espera | formulário |
| index.html | `form-clubes-clube-lavieen` | `lead_clube` | clube-lavieen | clubes | Entrar na lista de espera | formulário |
| index.html | `form-vale-presente-vale-presente` | `lead_vale_presente` | vale-presente | vale-presente | Montar meu vale-presente | formulário |
| index.html | `wpp-faq-geral` | `clique_whatsapp` | geral | faq | Tirar dúvida no WhatsApp | botão/link |
| index.html | `wpp-localizacao-geral` | `clique_whatsapp` | geral | localizacao | Agendar pelo WhatsApp | botão/link |
| index.html | `rota-localizacao-geral` | `clique_como_chegar` | geral | localizacao | Como chegar | botão/link |
| index.html | `tel-localizacao-geral` | `clique_telefone` | geral | localizacao | Ligar | botão/link |
| index.html | `ig-localizacao-geral` | `clique_instagram` | geral | localizacao | Instagram | botão/link |
| index.html | `wpp-cta-final-geral` | `clique_whatsapp` | geral | cta-final | Agendar minha avaliação | botão/link |
| index.html | `wpp-rodape-geral` | `clique_whatsapp` | geral | rodape | WhatsApp | botão/link |
| index.html | `ig-rodape-geral` | `clique_instagram` | geral | rodape | Instagram | botão/link |
| index.html | `wpp-flutuante-geral` | `clique_whatsapp` | geral | flutuante | Agendar | botão/link |
| endolaser.html | `ig-topo-endolaser` | `clique_instagram` | endolaser | topo | @dragessicacarneiroestetica | botão/link |
| endolaser.html | `wpp-header-endolaser` | `clique_whatsapp` | endolaser | header | Agendar avaliação | botão/link |
| endolaser.html | `wpp-hero-endolaser` | `clique_whatsapp` | endolaser | hero | Agendar avaliação de Endolaser | botão/link |
| endolaser.html | `wpp-indicacao-endolaser` | `clique_whatsapp` | endolaser | indicacao | Saber se é indicado para mim | botão/link |
| endolaser.html | `wpp-faq-endolaser` | `clique_whatsapp` | endolaser | faq | Tirar dúvida sobre Endolaser | botão/link |
| endolaser.html | `wpp-cta-final-endolaser` | `clique_whatsapp` | endolaser | cta-final | Agendar avaliação de Endolaser | botão/link |
| endolaser.html | `wpp-rodape-endolaser` | `clique_whatsapp` | endolaser | rodape | WhatsApp | botão/link |
| endolaser.html | `ig-rodape-endolaser` | `clique_instagram` | endolaser | rodape | Instagram | botão/link |
| endolaser.html | `wpp-flutuante-endolaser` | `clique_whatsapp` | endolaser | flutuante | Agendar | botão/link |