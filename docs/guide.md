# ARA 2671 — Meteorologist · Clouds: Detailed Usage Guide

![ARA 2671 banner](banner.svg)

## English

### Purpose
ARA 2671 is a local-first, trilingual (EN/PT/ES) earth and climate agent page for a **meteorologist** classifying and tracking **clouds**. It supports disciplined sky observation: genus and species, cloud-base and top estimates, coverage in oktas, optical thickness, and how a cloud field evolves between observation times. It complements — never replaces — official observations, satellite imagery, and numerical guidance.

### Opening the agent
1. Open `index.html` in any modern browser or use the GitHub Pages deployment. No account or server is required, and the page keeps working offline after loading.
2. Switch between English, Português, and Español; every label and result should change together (i18n parity).
3. Keep observations on the device: local-first means no data leaves the browser unless you export it yourself.

### Meteorologist workflow
1. **Fix the observation time** (UTC) and station or location before describing the sky, so entries stay comparable.
2. **Classify by level.** High: cirrus, cirrostratus, cirrocumulus. Middle: altocumulus, altostratus. Low: stratocumulus, stratus, cumulus, cumulonimbus. Note species (fibratus, lenticularis, castellanus, humilis, congestus) and features such as mammatus, virga, or pileus.
3. **Estimate coverage and base.** Record total cover in oktas, the base of the lowest significant layer, and whether bases are flat (stable layer) or ragged (scud, fractus).
4. **Read the sequence.** Cirrus thickening into cirrostratus, then altostratus, then nimbostratus is the classic warm-front progression; castellanus at dawn warns of later convection; a halo in cirrostratus signals ice crystals and approaching moisture.
5. **Cross-check physics.** Compare cloud base with the lifting condensation level from surface temperature and dew point; a base far below it suggests precipitation or a frontal surface aloft.
6. **Log evolution,** not just state: growth, dissipation, advection direction, and optical thickness changes every observation cycle.

### Quality rules
- Distinguish contrails and contrail cirrus from natural cirrus.
- Do not call every dark base a cumulonimbus: look for anvil, mammatus, thunder, or heavy showers.
- When unsure between two genera, record both candidates and the deciding feature you lacked.

### Troubleshooting
Blank page: reopen `index.html` with JavaScript enabled. Mixed languages: reload, then report the exact string. Stale Pages view: wait for the Pages workflow, then hard-refresh.

---

## Português

### Objetivo
O ARA 2671 é uma página de agente de terra e clima, local-first e trilíngue (EN/PT/ES), para um **meteorologista** que classifica e acompanha **nuvens**: gênero e espécie, base e topo estimados, cobertura em oitavos, espessura óptica e evolução do campo de nuvens entre horários de observação. Complementa — nunca substitui — observações oficiais, satélite e modelos numéricos.

### Como abrir
Abra `index.html` em navegador moderno ou use o GitHub Pages; sem conta ou servidor, funciona offline após carregar. Alterne EN/PT/ES conferindo a paridade de tradução; os dados ficam no aparelho.

### Fluxo do meteorologista
1. **Fixe hora (UTC) e local** antes de descrever o céu.
2. **Classifique por nível:** altas (cirrus, cirrostratus, cirrocumulus), médias (altocumulus, altostratus), baixas (stratocumulus, stratus, cumulus, cumulonimbus), com espécie e feições como mammatus, virga ou pileus.
3. **Estime cobertura em oitavos** e a base da camada significativa mais baixa; bases planas indicam camada estável, bases rasgadas indicam fractus.
4. **Leia a sequência:** cirrus engrossando para cirrostratus, altostratus e nimbostratus marca frente quente; castellanus ao amanhecer alerta convecção posterior; halo em cirrostratus indica cristais de gelo.
5. **Confronte a física:** compare a base com o nível de condensação por levantamento a partir de temperatura e ponto de orvalho.
6. **Registre a evolução:** crescimento, dissipação, direção de advecção e espessura óptica a cada ciclo.

### Qualidade
Distinga trilhas de condensação de cirrus naturais; nem toda base escura é cumulonimbus — procure bigorna, mammatus, trovão ou pancadas fortes.

---

## Español

### Objetivo
ARA 2671 es una página de agente de tierra y clima, local-first y trilingüe (EN/PT/ES), para un **meteorólogo** que clasifica y sigue las **nubes**: género y especie, base y cima estimadas, cobertura en octas, espesor óptico y evolución del campo nuboso entre observaciones. Complementa — nunca sustituye — observaciones oficiales, satélite y modelos numéricos.

### Cómo abrirlo
Abre `index.html` en un navegador moderno o usa GitHub Pages; sin cuenta ni servidor, funciona sin conexión tras cargar. Alterna EN/PT/ES verificando la paridad de traducción; los datos quedan en el dispositivo.

### Flujo del meteorólogo
1. **Fija hora (UTC) y lugar** antes de describir el cielo.
2. **Clasifica por nivel:** altas (cirrus, cirrostratus, cirrocumulus), medias (altocumulus, altostratus), bajas (stratocumulus, stratus, cumulus, cumulonimbus), con especie y rasgos como mammatus, virga o pileus.
3. **Estima cobertura en octas** y la base de la capa significativa más baja; bases planas, capa estable; bases rasgadas, fractus.
4. **Lee la secuencia:** cirrus que se espesa a cirrostratus, altostratus y nimbostratus marca frente cálido; castellanus al amanecer alerta convección posterior; halo en cirrostratus indica cristales de hielo.
5. **Contrasta la física:** compara la base con el nivel de condensación por ascenso desde temperatura y punto de rocío.
6. **Registra la evolución:** crecimiento, disipación, dirección de advección y espesor óptico en cada ciclo.

### Calidad
Distingue estelas de condensación de cirrus naturales; no toda base oscura es cumulonimbus: busca yunque, mammatus, trueno o chubascos fuertes.
