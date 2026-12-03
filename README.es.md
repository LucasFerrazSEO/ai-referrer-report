[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# ai-referrer-report

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`ai-referrer-report` es una herramienta de línea de comandos gratuita y de
código abierto que lee un CSV exportado de Google Analytics 4 e informa las
sesiones y conversiones que llegaron desde asistentes de IA (ChatGPT,
Perplexity, Gemini, Claude, Copilot y otros), por plataforma y por página de
destino. Clasifica el tráfico solo por la fuente o el referrer que registró
GA4, usando una lista abierta y versionada de dominios, y puede imprimir una
regex lista para un grupo de canales personalizado de GA4. Funciona sin
conexión en tu máquina y no envía ningún dato a ningún servidor.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

La herramienta imprime su informe en portugués de Brasil.

## De un vistazo

| | |
|---|---|
| Qué es | Informe de tráfico de IA en GA4 en línea de comandos (informe de referentes de IA) |
| Para quién es | Usuarios de GA4 que necesitan medir visitas y conversiones de asistentes de IA |
| Problema que resuelve | GA4 agrupa la mayoría de las visitas de asistentes de IA en el canal genérico Referral, lo que dificulta contarlas |
| Qué verifica | Clasificación por la fuente o el referente registrado, sesiones y conversiones por plataforma de IA, páginas de destino con más sesiones, fuentes ambiguas, regex para un grupo de canales personalizado de GA4 |
| Entrada | CSV exportado de GA4 (informe de adquisición de tráfico o exploración) |
| Salida | Informe en la terminal, CSV por plataforma (`--csv`), JSON completo (`--json`), regex para GA4 (`--print-regex`) |
| Requisitos | Python 3.9+, solo biblioteca estándar |
| Dónde se ejecuta | Localmente y sin conexión, ningún dato se envía a un servidor |
| Idioma del informe | Portugués de Brasil |
| Superficies relacionadas | ChatGPT, Perplexity, Gemini, Claude, Copilot, GA4 |
| Limitaciones | El resultado es un piso, porque las visitas de IA sin referente aparecen como directas y no se cuentan |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Qué verifica](#qué-verifica)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

Las visitas desde asistentes de IA se reparten entre muchos dominios de
referencia y, por defecto, GA4 agrupa la mayoría de ellas en el canal
genérico Referral. Para responder preguntas simples (cuántas sesiones
vinieron de ChatGPT el mes pasado, a qué páginas llegaron, si alguna
convirtió) hay que comparar cada fuente con una lista de dominios de IA.

Esa lista es la única regla aquí. La herramienta no adivina. Parte del
tráfico que viene de IA llega sin referrer (apps móviles, un enlace copiado,
navegadores o configuraciones que eliminan el encabezado) y GA4 lo registra
como directo. `ai-referrer-report` no intenta estimar esa parte, así que sus
números son un piso, no el total.

## Qué verifica

1. **Clasificación por la fuente real.** Cada valor de "Session source"
   / "Origem da sessão" o "Page referrer" / "Referenciador da página" se
   compara con `ai_referrers.json`. Un host coincide cuando es igual a un
   dominio listado o es un subdominio de él (`www.perplexity.ai` cuenta
   como `perplexity.ai`). También se aceptan valores de "Session source /
   medium" como `chatgpt.com / referral`.
2. **Plataformas.** `chatgpt`, `perplexity`, `gemini`, `claude`, `copilot`
   y `outra-ia` (otra IA: You.com, Phind, Poe, DeepSeek, Meta AI, Grok,
   Mistral Le Chat, Kagi Assistant).
3. **Totales y proporciones.** Sesiones, sesiones con interacción, usuarios
   y conversiones ("Key events" / "Eventos principais") por plataforma, la
   proporción sobre todas las sesiones del archivo y la proporción sobre las
   sesiones de IA.
4. **Páginas de destino.** Cuando el archivo tiene "Landing page" / "Página
   de destino", las N páginas principales por sesiones de IA, con la
   división por plataforma.
5. **Fuentes ambiguas.** Las entradas con `path_prefix` (Kagi Assistant
   está en `kagi.com/assistant`, mientras que `kagi.com` también es un
   buscador) solo coinciden cuando el valor lleva la ruta, lo que ocurre con
   Page referrer. Con Session source, que lleva solo el host, esas filas se
   listan como ambiguas y quedan fuera de los totales.
6. **Regex para GA4.** `--print-regex` imprime una regex para todas las
   plataformas de IA y una por plataforma, generadas a partir de la misma
   lista.

Las líneas de comentario de GA4 que empiezan con `#` al inicio de la
exportación se omiten. El separador (`,` o `;`) y el separador decimal se
detectan automáticamente.

## Requisitos

Python 3.9 o superior. Solo biblioteca estándar, sin dependencias externas.

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/ai-referrer-report.git
cd ai-referrer-report
```

## Uso

**1. Exporta los datos de GA4.** En el informe Adquisición de tráfico (o en
una Exploración), usa "Session source" como dimensión, agrega opcionalmente
"Landing page" como dimensión secundaria y descarga la tabla como CSV.

**2. Ejecuta la herramienta.**

```bash
python ai_referrer_report.py examples/ga4-traffic-acquisition-example.csv
```

**3. Lee el informe.** Salida real del archivo de ejemplo en `examples/`,
que usa `example.com` y números inventados (datos ficticios). La
herramienta imprime su informe en portugués de Brasil.

```
=== ai-referrer-report: examples/ga4-traffic-acquisition-example.csv ===
Coluna de origem: "Origem da sessão" | 15 linha(s) | lista de domínios versão 2026-09-28
Sessões no arquivo: 3.991 | vindas de IA: 169 (4,2%) | conversões de IA: 6 de 39

-- POR PLATAFORMA --
  plataforma   sessões  % total    % IA  engaj.  usuários  conv.  origens
  chatgpt          105     2,6%   62,1%      81        95      4  chatgpt.com
  perplexity        28     0,7%   16,6%      23        26      1  perplexity.ai, www.perplexity.ai
  gemini            15     0,4%    8,9%      11        14      1  gemini.google.com
  claude             9     0,2%    5,3%       8         9      0  claude.ai
  copilot            9     0,2%    5,3%       5         9      0  copilot.microsoft.com, edgeservices.bing.com
  outra-ia           3     0,1%    1,8%       2         3      0  chat.deepseek.com

-- PÁGINAS DE DESTINO COM MAIS SESSÕES DE IA (top 10) --
      68 sessões, 3 conv.  /servicos/criacao-de-sites/  (chatgpt 64, copilot 4)
      63 sessões, 2 conv.  /blog/quanto-custa-um-site/  (chatgpt 41, perplexity 22)
      15 sessões, 1 conv.  /servicos/consultoria-de-seo/  (gemini 15)
      12 sessões, 0 conv.  /blog/o-que-e-seo/  (claude 9, outra-ia 3)
      11 sessões, 0 conv.  /  (perplexity 6, copilot 5)

-- ORIGENS AMBÍGUAS (host de IA que exige caminho, não classificadas) --
  kagi.com: 4 sessão(ões)

(Só a origem registrada pelo GA4. Tráfego de IA que chega sem referenciador aparece como direto e não é estimado aqui: o número é um piso.)
```

Los números se muestran en formato brasileño (punto para los miles, coma
para los decimales).

**4. Imprime la regex para un grupo de canales personalizado de GA4.**

```bash
python ai_referrer_report.py --print-regex
```

Salida real (abreviada):

```
# Todas as plataformas de IA (condição: Origem da sessão / Session source, corresponde à regex)
^(.*\.)?(bard\.google\.com|chat\.deepseek\.com|chat\.mistral\.ai|chat\.openai\.com|chatgpt\.com|claude\.ai|copilot\.microsoft\.com|edgeservices\.bing\.com|gemini\.google\.com|grok\.com|meta\.ai|perplexity\.ai|phind\.com|poe\.com|x\.ai|you\.com)$

# Por plataforma
chatgpt: ^(.*\.)?(chat\.openai\.com|chatgpt\.com)$
perplexity: ^(.*\.)?(perplexity\.ai)$
...
```

En GA4, crea un canal en un grupo de canales personalizado con la condición
Fuente "coincide con la regex" y pega la línea. La página de ayuda de GA4
sobre
[grupos de canales personalizados](https://support.google.com/analytics/answer/13051316)
(consultada en 2026) explica dónde está la configuración e incluye un
ejemplo de asistentes de IA. Coloca el nuevo canal por encima de Referral en
el orden de canales; de lo contrario, la regla de Referral captura esas
sesiones primero.

**5. Guarda el resultado.** `--csv` escribe el resumen por plataforma;
`--json` escribe el informe completo, incluidas las páginas de destino y las
fuentes ambiguas. Usa `-` para imprimir en pantalla.

```bash
python ai_referrer_report.py export.csv --csv platforms.csv --json report.json
```

**6. Usa tu propia lista de dominios** si quieres agregar o quitar
plataformas.

```bash
python ai_referrer_report.py export.csv --referrers my-list.json
```

## Preguntas frecuentes

**¿Por qué la herramienta no cuenta el tráfico directo que probablemente vino de IA?**
Porque no hay una forma confiable de distinguirlo en GA4. Cualquier
división del tráfico directo sería una estimación, y esta herramienta
informa solo lo que se registró. Trata el resultado como un mínimo.

**¿Por qué kagi.com aparece como ambiguo?**
`kagi.com` aloja tanto un buscador como un asistente de IA. La dimensión
Session source solo lleva el host, así que la herramienta no puede saber
cuál envió la visita. Con la dimensión Page referrer, que lleva la URL
completa, `kagi.com/assistant` se clasifica como IA.

**¿Cómo agrego una nueva plataforma de IA?**
Edita `ai_referrers.json`, agrega el dominio en la plataforma correcta (o
en `outra-ia`) y cambia el campo `version`. Los pull requests con nuevos
dominios son bienvenidos, idealmente con una fuente pública que muestre el
referrer.

**¿La herramienta es gratuita y necesita conexión a internet?**
Es gratuita y de código abierto con licencia MIT. Solo lee el archivo local
que le pasas; ningún dato sale de tu máquina.

## Limitaciones

El resultado es un piso: las visitas de IA sin referrer aparecen como
directas y no se cuentan. Session source puede venir de un `utm_source`
agregado por la propia plataforma, y se cuenta tal como lo registró GA4. La
lista de dominios cambia con el tiempo y necesita revisión. La herramienta
lee una tabla por archivo y no combina rangos de fechas ni propiedades. Las
sesiones y conversiones siguen la configuración de atribución de GA4 del
informe que exportaste.

## Metodología

La herramienta proviene de la regla interna de atribución usada en
[lucasferrazseo.com](https://lucasferrazseo.com): una visita se atribuye
solo por su fuente real registrada, y el tráfico sin referrer nunca se
reasigna a IA por inferencia. Aquí está generalizada para uso público, con
una lista abierta de dominios en lugar de configuraciones específicas del
sitio.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [Tráfego de IA no GA4 com o canal AI Assistant](https://lucasferraz.com/blog/trafego-de-ia-no-ga4/) (artículo en lucasferraz.com): cómo aislar el tráfico de IA en GA4 con el canal AI Assistant o un canal personalizado, y los límites del referrer ausente.
- [Banner de cookies, cache do Cloudflare e GA4](https://lucasferraz.com/blog/consentimento-cache-e-trafego-de-ia/) (artículo en lucasferraz.com): cómo el banner de cookies combinado con el HTML en caché de la CDN puede romper la medición, y la corrección.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [ai-crawler-log-parser](https://github.com/LucasFerrazSEO/ai-crawler-log-parser): CLI que clasifica los accesos del log del servidor por bot de IA conocido (GPTBot, ClaudeBot, PerplexityBot y otros).
- [citation-round-logger](https://github.com/LucasFerrazSEO/citation-round-logger): CLI que registra rondas de citación en IA y calcula el share of voice por marca.
- [geo-measurement-protocol](https://github.com/LucasFerrazSEO/geo-measurement-protocol): Protocolo abierto y reproducible para medir la citación y la recomendación de marca en las superficies de búsqueda con IA.
- [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list): Lista versionada de crawlers de IA (búsqueda y entrenamiento) con verificador de robots.txt.

## Cómo contribuir

Los reportes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/ai-referrer-report/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Consulta [LICENSE](LICENSE).
