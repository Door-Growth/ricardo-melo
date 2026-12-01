# Tracking: Ricardo Melo Advogados

## Implementação

O núcleo compartilhado está em `assets/js/tracking.js`, incluído com `defer` nas sete páginas HTML monitoradas. Os estilos exclusivos do aviso de privacidade estão em `assets/css/tracking.css`. Não há Google Tag Manager.

| Plataforma | Identificador |
| --- | --- |
| GA4 | `G-3435WNQZB1` |
| Google Ads | `AW-17993217235` |
| Meta Pixel | `1655339665813470` |
| Conversão institucional | `AW-17993217235/o71fCM35zYodENPp6oND` |
| Conversão LP de IR | `AW-17993217235/aA0ICMr5zYodENPp6oND` |

## Carregamento e dados

Por decisão do escritório, o site não exibe aviso de cookies: Google Analytics, Google Ads e Meta Pixel carregam em todas as visitas e o Consent Mode do Google começa como concedido. Ao carregar, cria-se um ID anônimo aleatório e um ID de sessão, e os parâmetros de campanha permitidos são preservados na sessão. Só são aceitos `utm_*`, `gclid`, `gbraid`, `wbraid`, `fbclid`, `msclkid` e `ttclid`; outros parâmetros não são repassados na localização enviada aos fornecedores. Campos não definidos são omitidos. Não se envia nome, telefone, e-mail, mensagem ou conteúdo de formulário aos pixels.

O número usado em todos os links de WhatsApp é `5511989364496`. A mensagem inclui um `lead_id` aleatório de referência (`RME-ST-*` no institucional, `RME-IR-*` na landing page), sem relação com a identidade da pessoa. Cliques de conversão iguais são deduplicados por 24 horas por página/grupo e identificador da sessão; cliques adicionais geram `whatsapp_repeat_click` no GA4, sem conversão de Ads/Meta.

## Door (CRM)

No clique em WhatsApp, o site envia à Door (`https://api.doorgrowth.com.br/px/e`, chave pública `dpx_G2x1UemVfyXs`) o `lead_id` que vai na mensagem (`Ref: RME-…`) e os identificadores do clique: `gclid`/`gbraid`/`wbraid`/`fbclid`/`_fbc`/`_fbp`, `_ga` e as `utm_*`. Não vai nome, telefone, e-mail nem mensagem.

Quando a pessoa manda a mensagem, a Door reconhece o `Ref` e liga a conversa à origem. A partir daí, cada etapa do atendimento (Lead, Qualificado, Docs recebidos, Contrato enviado, Ganho) vira conversão pelo servidor da Door: API de Conversões da Meta, GA4 (Measurement Protocol, na mesma sessão pelo `_ga`) e Google Ads (conversões offline pelo `gclid`). Os eventos do navegador continuam só pelos pixels desta página: a Door não carrega outro Pixel nem conta a visita ou o clique de novo (`skipMeta`).

## Eventos

- `page_view`: uma vez por carregamento, enviado manualmente ao GA4 após autorização de Analytics.
- `lead_site_whatsapp`: clique em WhatsApp no site institucional; Ads usa o rótulo de conversão institucional e Meta recebe o evento customizado correspondente.
- `lead_lp_isencao_ir`: clique em WhatsApp na landing de isenção; Ads usa o rótulo específico da LP e Meta recebe o evento customizado correspondente.
- `cta_click`, `view_isencao_ir`, `view_practice_area`, `faq_open`, `click_phone`, `click_email`, `click_maps` e `scroll`: eventos secundários GA4, condicionados ao consentimento de Analytics.
- `scroll` manual envia 25%, 50% e 75%. O marco de 90% deve vir do evento automático `scroll` do GA4 Enhanced Measurement, se habilitado na propriedade, evitando duplicidade no código.

Os eventos compartilham contexto de página, dispositivo e campanha e, quando disponíveis e autorizados, IDs de sessão/cliente GA4 e cookies `_fbp`/`_fbc`. Os valores de navegador e sistema operacional são categóricos, derivados do user agent, sem armazenar o user agent bruto.

## Verificação

1. Abra uma página e confirme que `googletagmanager.com` e `connect.facebook.net` carregam, sem janela de cookies.
2. Inspecione GA4 DebugView, Google Tag Assistant/diagnóstico de conversões e Meta Events Manager > Test Events.
4. Clique em WhatsApp sem enviar a mensagem. Confirme o número, o prefixo do `lead_id`, `button_location`, grupo/página e rótulo Ads correspondente. Não usar clique de teste em produção para gerar conversões reais; prefira ambiente de teste e ferramentas oficiais.
5. Verifique `?debug_mode=true` para logs técnicos no console. A opção não deve ser usada em links de campanha reais.

Testes locais automatizados executados nesta alteração: sintaxe JavaScript, presença única dos arquivos comuns nas sete páginas, configuração dos identificadores/links e estado de consentimento inicial sem scripts de terceiros. O envio real depende das propriedades e contas externas; não foi possível confirmar recebimento no GA4, Ads ou Meta a partir deste workspace.

## Pendências antes de produção

- Publicar Política de Privacidade e informações completas sobre cookies/finalidades e responsáveis pelo tratamento; os documentos aprovados não estavam no projeto.
- Confirmar no GA4 a ativação de Enhanced Measurement > Scrolls (para 90%) e testar os dois rótulos no Tag Assistant.
- Executar validação controlada em cada conta conectada, garantindo que eventos de teste não sejam contabilizados como leads reais.

