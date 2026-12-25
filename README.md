# Tarifas indexadas · Precio de la luz hora a hora en 24 países de Europa

**[electricityprices.v2charge.com](https://electricityprices.v2charge.com)** — precio horario de la luz con
tarifa indexada en **España** (2.0TD, 3.0TD y 6.1TD) y en **Portugal** (simples, bi-horária, tri-horária, BTE
y media tensión), **Países Bajos** (contrato dinámico), **Alemania** (con § 14a Modul 3), **Bélgica**, **Dinamarca**, **Estonia**, **Letonia**, **Lituania**,
**Austria**, **Francia** (offre dynamique), **Suecia** (SE1–SE4), **Finlandia** (pörssisähkö), **Italia** (PUN), **Chequia**, **Polonia**, **Noruega**, **Irlanda**,
**Grecia**, **Eslovenia**, **Rumanía**, **Luxemburgo**, **Hungría** y **Eslovaquia**, hoy, mañana y previsión de los próximos días. Precio de compra y de venta de excedentes
de autoconsumo. Con **API REST pública y gratuita**, sin registro. Una web por país en su idioma (la portada elige
según el idioma del navegador).

> **Nuevo dominio (23-nov-2026):** `tarifaelectrica.v2charge.com` pasa a ser `electricityprices.v2charge.com`. Las
> integraciones que usan el dominio anterior **siguen funcionando sin cambios**: la API responde igual en los dos y
> la web redirige al nuevo. Recomendamos actualizar la URL cuando te venga bien.

[![Web de precios de la luz indexada](docs/web.png)](https://electricityprices.v2charge.com)

| | |
|---|---|
| España | https://electricityprices.v2charge.com/ · mañana: https://electricityprices.v2charge.com/precio-luz-manana |
| Portugal (português) | https://electricityprices.v2charge.com/pt/ |
| Países Bajos (Nederlands) | https://electricityprices.v2charge.com/nl/ |
| Alemania (Deutsch) | https://electricityprices.v2charge.com/de/ |
| Bélgica (Nederlands) | https://electricityprices.v2charge.com/be/ |
| Dinamarca (dansk) | https://electricityprices.v2charge.com/dk/ |
| Austria (Deutsch) | https://electricityprices.v2charge.com/at/ |
| Estonia (eesti) | https://electricityprices.v2charge.com/ee/ |
| Lituania (lietuvių) | https://electricityprices.v2charge.com/lt/ |
| Letonia (latviešu) | https://electricityprices.v2charge.com/lv/ |
| Francia (français) | https://electricityprices.v2charge.com/fr/ |
| Suecia (svenska) | https://electricityprices.v2charge.com/se/ |
| Finlandia (suomi) | https://electricityprices.v2charge.com/fi/ |
| Italia (italiano) | https://electricityprices.v2charge.com/it/ |
| Chequia (čeština) | https://electricityprices.v2charge.com/cz/ |
| Polonia (polski) | https://electricityprices.v2charge.com/pl/ |
| Noruega (norsk) | https://electricityprices.v2charge.com/no/ |
| Irlanda (English) | https://electricityprices.v2charge.com/ie/ |
| Grecia (ελληνικά) | https://electricityprices.v2charge.com/gr/ |
| Eslovenia (slovenščina) | https://electricityprices.v2charge.com/si/ |
| Rumanía (română) | https://electricityprices.v2charge.com/ro/ |
| Luxemburgo (français) | https://electricityprices.v2charge.com/lu/ |
| Hungría (magyar) | https://electricityprices.v2charge.com/hu/ |
| Eslovaquia (slovenčina) | https://electricityprices.v2charge.com/sk/ |
| Países disponibles (API) | `https://electricityprices.v2charge.com/v1/countries` |
| API | `https://electricityprices.v2charge.com/v1/…` (también en el dominio anterior) |
| Guía para asistentes de IA | https://electricityprices.v2charge.com/llms.txt |

## Qué ofrece

- **Precio de hoy y de mañana**, hora a hora, para 2.0TD, 3.0TD y 6.1TD (Península) y para Portugal
  continental (BTN simples, bi-horária y tri-horária; BTN > 20,7 kVA; BTE y MT tetra-horárias; ciclo diário y
  semanal), Países Bajos (contrato dinámico, con y sin energiebelasting y btw), Alemania (10 grandes
  Netzbetreiber, también con § 14a Modul 3), Bélgica (Fluvius, ORES, RESA y Sibelga), Dinamarca (12 distribuidores),
  Estonia, Letonia, Lituania, Austria (14 zonas de red), Francia (TURPE en Base y Heures creuses), Suecia (13
  combinaciones de zona y distribuidora), Finlandia (16 tarifas de 6 distribuidoras) e Italia (PUN horario con
  transporte, oneri y accise). Novedades de diciembre de 2026: Chequia, Polonia, Noruega, Irlanda, Grecia, Eslovenia,
  Rumanía, Luxemburgo, Hungría y Eslovaquia, con las tarifas de red (peajes) separadas de los impuestos, y el precio
  oficial de los excedentes de autoconsumo con el PVPC (`product=pvpc`).
- **Previsión de los próximos días** en los 24 países, hora a hora y con su rango probable, para decidir si cargar hoy o
  esperar (`/v1/prices/forecast`). Es orientativa: cada día pasa a oficial cuando se publica.
- **Precio de ahora** destacado en la web, con las próximas horas y la más barata de las siguientes 12 h;
  en el móvil, vista de lista hora a hora.
- **Compra y venta**: precio de la energía consumida y valor de los excedentes vertidos.
- **Periodo tarifario** de cada hora (P1…P6), con fines de semana y festivos nacionales.
- **Horas más baratas** y mejor franja para programar cargas: coche eléctrico, batería, bomba de calor.
- **Simulación de factura** a partir del consumo horario, con excedentes e impuestos.
- **Histórico** desde enero de 2026 y rutas por fecha compatibles con integraciones Node-RED existentes.

## Cuándo consultar

| Qué | Desde (hora peninsular) |
|---|---|
| Precios de hoy | Todo el día |
| Precios de mañana (3.0TD y 6.1TD definitivos, 2.0TD provisional) | 13:15 |
| Precios de mañana definitivos en todas las tarifas | **21:00** |

El mercado diario se publica hacia las 13:00 y ya no cambia. En 2.0TD los costes de ajuste del sistema se
publican hacia las 20:45; hasta entonces se estiman y las horas llevan `"provisional": true`. **Una consulta al
día a partir de las 21:00** deja todas las tarifas cerradas para mañana.

## Uso de la API

- Sin autenticación. Respuestas JSON. Precios en **€/kWh**, sin impuestos (`compra_eur_kwh`) y con impuestos
  (`compra_con_impuestos_eur_kwh`), horas en hora peninsular.
- **Límite: 30 peticiones por minuto por IP.** Si se supera, `429` con cabecera `Retry-After` (segundos de espera).
- Los precios cambian como mucho una vez al día: guarda la respuesta y reutilízala.
- Opcional: identifica tu integración con la cabecera `X-API-Key: <tu-identificador>` (no es secreta).

### Primeros pasos

```bash
# Precio de la hora actual (2.0TD)
curl "https://electricityprices.v2charge.com/v1/prices/now?tariff=2.0TD"

# Todo el día de mañana (3.0TD)
curl "https://electricityprices.v2charge.com/v1/prices/tomorrow?tariff=3.0TD"

# Las 3 horas más baratas y la mejor franja de 3 horas
curl "https://electricityprices.v2charge.com/v1/prices/cheapest?tariff=2.0TD&n=3&block=3"
```

Respuesta de una hora:

```json
{
  "ts_local": "2026-10-14T20:00:00+02:00",
  "period": "P1",
  "compra_eur_kwh": 0.472063,
  "venta_eur_kwh": 0.289803,
  "provisional": false,
  "pmd_eur_mwh": 293.39,
  "ajustes_eur_mwh": 42.59,
  "perdidas_pct": 15.62,
  "components_eur_kwh": { "energia": 0.37451, "peaje": 0.033261, "cargo": 0.064292 }
}
```

### Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/v1/prices?tariff=2.0TD&on=AAAA-MM-DD` | Precios hora a hora de un día, con resumen |
| GET | `/v1/prices/tomorrow?tariff=…` | Precios de mañana (`404` antes de ~13:00) |
| GET | `/v1/prices/now?tariff=…` | Precio de la hora en curso |
| GET | `/v1/prices/cheapest?tariff=…&n=4&block=3` | Horas más baratas y mejor franja contigua |
| POST | `/v1/simulate` | Factura estimada con consumo horario y excedentes |
| GET | `/v1/status` | Qué días tienen precios publicados y si son definitivos |
| GET | `/v1/periods?tariff=…&on=…` | Periodo tarifario de cada hora |
| GET | `/v1/regulated?tariff=…` | Peajes y cargos vigentes |
| GET | `/v1/countries` | Países disponibles, con su web y sus tarifas |
| GET | `/v1/prices/forecast?tariff=…&days=7` | Hoy y próximos días: oficial + **previsión** en los 24 países; en España también PVPC y mercado OMIE |

`tariff`: España `2.0TD`, `3.0TD` o `6.1TD` · Portugal (horas de Lisboa; precios con la Tarifa de Acesso às
Redes, sin IVA):

| Portugal | Suministro | Periodos |
|---|---|---|
| `PT-SIMPLES` | BTN ≤ 20,7 kVA | Simples |
| `PT-BI`, `PT-BI-SEMANAL` | BTN ≤ 20,7 kVA | Vazio, Fora de vazio |
| `PT-TRI`, `PT-TRI-SEMANAL` | BTN ≤ 20,7 kVA | Ponta, Cheias, Vazio |
| `PT-TRI-41`, `PT-TRI-41-SEMANAL` | BTN 27,6–41,4 kVA | Ponta, Cheias, Vazio |
| `PT-BTE`, `PT-BTE-SEMANAL` | Baja tensión especial | Ponta, Cheias, Vazio normal, Super vazio |
| `PT-MT` | Media tensión (ciclo semanal, festivos como domingo) | Ponta, Cheias, Vazio normal, Super vazio |

Sin sufijo = ciclo diario; `-SEMANAL` = ciclo semanal.

Países Bajos: contrato dinámico (hora de Ámsterdam, sin periodos) por tramo de consumo anual: `NL` (hasta
10.000 kWh/año), `NL-SCHIJF3` (10–50 MWh), `NL-SCHIJF4` (50 MWh – 10 GWh) y `NL-SCHIJF5` (más de 10 GWh). En la
web neerlandesa se muestra por defecto el precio con energiebelasting y btw (`compra_con_impuestos_eur_kwh`), que es
el que publican allí las comercializadoras dinámicas. No incluye costes fijos (netbeheer, vastrecht).

Alemania (`DE-WESTNETZ`, `DE-BAYERNWERK`, `DE-NETZEBW`, `DE-EDIS`, `DE-AVACON`, `DE-MITNETZ`, `DE-SHNETZ`,
`DE-BERLIN`, `DE-HAMBURG`, `DE-EWE`): Netzentgelt 2026 de cada Netzbetreiber, Konzessionsabgabe, Umlagen
(KWKG, Offshore, Aufschlag für besondere Netznutzung), Stromsteuer y MwSt.; con `-14A` (p. ej. `DE-WESTNETZ-14A`),
el Netzentgelt por franjas del § 14a Modul 3 (HT/ST/NT) para wallbox o bomba de calor. Sin Grundpreis ni
Messstellenbetrieb. Bélgica (`BE-FLUVIUS-ANTWERPEN` y las otras 7 zonas de Fluvius, `BE-ORES`, `BE-RESA`,
`BE-SIBELGA`, con `-BIHORAIRE` e `-IMPACT` donde existen): tarifa de red por kWh con transporte (Elia), recargos y
certificados verdes, bijzondere accijns y 6 % de IVA; sin el capaciteitstarief flamenco (es por kW) ni cuotas fijas.

Dinamarca (`DK-RADIUS`, `DK-CERIUS`, `DK-N1`… por distribuidor), Estonia (`EE-VORK1/2/4/5`), Letonia
(`LV-PAMATA`, `LV-SPECIALAIS`), Lituania (`LT-STANDARTINIS-1/2/4`, `LT-EFEKTYVUS-1/2/4`, `LT-NAMAI-1/2`) y Austria
(`AT-<ZONA>` y `AT-<ZONA>-SNAP` con la tarifa reducida de verano): mercado diario, peajes de red y cargos regulados
por kWh de cada franja, en hora local. Sin cuotas fijas.

Francia (`FR-CU4` cliente «Base», `FR-MU4` cliente «Heures creuses», `FR-LU`): parte de energía del TURPE 7 en 4
franjas (horas punta/valle × invierno noviembre–marzo / verano); horas valle 22–6 h por defecto (Enedis
las fija para cada contador). Suecia (`SE3-ELLEVIO`, `SE3-VATTENFALL-T4`, `SE4-EON-SYD-VILLA`…): zona SE1–SE4 +
distribuidora, con överföringsavgift; peajes en coronas pasados a € con el cambio del BCE.
Finlandia (`FI-CARUNA-YLEIS`, `FI-ELENIA-YO`, `FI-HELEN-AIKA`…): siirtomaksu de cada distribuidora.
Chequia (`CZ-CEZ-D02D`, `CZ-EGD-D02D`, `CZ-PRE-D02D` y las `-D61D` de fin de semana), Polonia (`PL-TAURON-G11/G12/G12W`,
`PL-PGE-`, `PL-ENEA-`, `PL-ENERGA-`, `PL-STOEN-`), Hungría (`HU-MVM-D`), Rumanía (`RO-RER`, `RO-DEER`, `RO-DEO`,
`RO-DELGAZ`) y Eslovaquia (`SK-ZSD-D1/D2`, `SK-SSD-D1/D2`): mercado diario por cuarto de hora más la tarifa de red
regulada de cada operador (con sus franjas) y los cargos del país, en hora local; la API siempre responde en euros
por kWh y la web muestra la moneda local (CZK, PLN, HUF, RON). Noruega (`NO1-ELVIA`, `NO2-LEDE`, `NO3-TENSIO-TS`,
`NO4-ARVA`, `NO5-BKK`…): zona NO1–NO5 + distribuidora, con el nettleie por franjas; las tarifas del norte (Arva,
Barents Nett) van sin mva y, en Finnmark, sin elavgift. Irlanda (`IE-ELECTRIC-IRELAND-DYNAMIC`,
`IE-ENERGIA-SMART-TRACK`, `IE-BORD-GAIS-SMART-DYNAMIC`), Grecia (`GR-DYNAMIC`), Eslovenia (`SI-PETROL-DINAMICNA`) y
Luxemburgo (`LU-ENOVOS-DYNAMIC`): contratos dinámicos de contador inteligente con los peajes de red y los impuestos
de cada país. Los peajes (tarifas de red) van siempre separados de los impuestos y se actualizan cuando el regulador
los modifica.

Italia (`IT-DOMESTICO`): PUN Index GME horario + pérdidas, transporte y oneri ASOS/ARIM; `period` es la
fascia F1/F2/F3 y `venta_eur_kwh` el PUN. Fonte PUN: Gestore dei Mercati Energetici S.p.A.

`GET /v1/countries` devuelve los países con su nombre, idioma, zona horaria, web, la lista de sus tarifas y el
nombre del producto en cada país (`product_name`: «Tarifa indexada», «Dynamisch energiecontract», «Pörssisähkö»,
«Offre à tarification dynamique»…; `product_name_es` y la etiqueta corta `product_short`).

### Impuestos

Mismo criterio en todos los países y también en las horas previstas: `compra_eur_kwh` va **sin impuestos**, y
cada hora trae `impuestos_eur_kwh` (`impuesto_electrico` e `iva`) y `compra_con_impuestos_eur_kwh`, el precio final
por kWh con los tipos vigentes en esa fecha (en España, por ejemplo, el IVA del 10 % y el impuesto eléctrico del
0,5 % entre el 22 de marzo y el 31 de mayo de 2026). No incluye términos fijos ni de potencia. Tabla de tipos por
país: [docs de la API](https://electricityprices.v2charge.com/llms.txt).

### Nombres de las tarifas

`GET /v1/tariffs` devuelve en `catalog` el país y el nombre de cada tarifa para mostrarlo en una app, con el
formato "País · tarifa (para quién)", en el idioma del país (`name`) y en español (`name_es`).

| `tariff` | Nombre en la app (idioma del país) | Nombre en español |
|---|---|---|
| `2.0TD` | España · 2.0TD (hasta 15 kW) | España · 2.0TD (hasta 15 kW) |
| `3.0TD` | España · 3.0TD (más de 15 kW) | España · 3.0TD (más de 15 kW) |
| `6.1TD` | España · 6.1TD (alta tensión) | España · 6.1TD (alta tensión) |
| `PT-SIMPLES` | Portugal · Simples | Portugal · Simple |
| `PT-BI` | Portugal · Bi-horária (ciclo diário) | Portugal · Bihoraria (ciclo diario) |
| `PT-TRI` | Portugal · Tri-horária (ciclo diário) | Portugal · Trihoraria (ciclo diario) |
| `PT-BI-SEMANAL` | Portugal · Bi-horária (ciclo semanal) | Portugal · Bihoraria (ciclo semanal) |
| `PT-TRI-SEMANAL` | Portugal · Tri-horária (ciclo semanal) | Portugal · Trihoraria (ciclo semanal) |
| `PT-TRI-41` | Portugal · Tri-horária > 20,7 kVA (ciclo diário) | Portugal · Trihoraria > 20,7 kVA (ciclo diario) |
| `PT-TRI-41-SEMANAL` | Portugal · Tri-horária > 20,7 kVA (ciclo semanal) | Portugal · Trihoraria > 20,7 kVA (ciclo semanal) |
| `PT-BTE` | Portugal · BTE (ciclo diário) | Portugal · BTE (ciclo diario) |
| `PT-BTE-SEMANAL` | Portugal · BTE (ciclo semanal) | Portugal · BTE (ciclo semanal) |
| `PT-MT` | Portugal · Média tensão | Portugal · Media tensión |
| `NL` | Nederland · Dynamisch (tot 10.000 kWh/jaar) | Países Bajos · Dinámica (hasta 10.000 kWh/año) |
| `NL-SCHIJF3` | Nederland · Dynamisch zakelijk (10–50 MWh/jaar) | Países Bajos · Dinámica empresas (10–50 MWh/año) |
| `NL-SCHIJF4` | Nederland · Dynamisch zakelijk (50 MWh – 10 GWh/jaar) | Países Bajos · Dinámica empresas (50 MWh – 10 GWh/año) |
| `NL-SCHIJF5` | Nederland · Dynamisch grootverbruik (> 10 GWh/jaar) | Países Bajos · Dinámica gran consumo (> 10 GWh/año) |
| `DK-RADIUS` | Danmark · Radius (C-kunde) | Dinamarca · Radius (hogares) |
| `DK-CERIUS` | Danmark · Cerius (C-kunde) | Dinamarca · Cerius (hogares) |
| `DK-N1` | Danmark · N1 (C-kunde) | Dinamarca · N1 (hogares) |
| `DK-N1-344` | Danmark · N1 område 344 (C-kunde) | Dinamarca · N1 zona 344 (hogares) |
| `DK-VORES-ELNET` | Danmark · Vores Elnet (C-kunde) | Dinamarca · Vores Elnet (hogares) |
| `DK-KONSTANT` | Danmark · Konstant (C-kunde) | Dinamarca · Konstant (hogares) |
| `DK-TREFOR` | Danmark · TREFOR El-net (C-kunde) | Dinamarca · TREFOR El-net (hogares) |
| `DK-DINEL` | Danmark · Dinel (C-kunde) | Dinamarca · Dinel (hogares) |
| `DK-NORD-ENERGI` | Danmark · Nord Energi Net (C-kunde) | Dinamarca · Nord Energi Net (hogares) |
| `DK-TREFOR-OST` | Danmark · TREFOR El-net Øst (C-kunde) | Dinamarca · TREFOR El-net Øst (hogares) |
| `DK-NOE` | Danmark · NOE Net (C-kunde) | Dinamarca · NOE Net (hogares) |
| `DK-ELNET-MIDT` | Danmark · Elnet Midt (C-kunde) | Dinamarca · Elnet Midt (hogares) |
| `AT-BURGENLAND` | Österreich · Burgenland (Netzebene 7) | Austria · Burgenland (baja tensión) |
| `AT-BURGENLAND-SNAP` | Österreich · Burgenland (Netzebene 7, Sommer-Niedertarif) | Austria · Burgenland (baja tensión, tarifa reducida de verano) |
| `AT-KAERNTEN` | Österreich · Kärnten (Netzebene 7) | Austria · Carintia (baja tensión) |
| `AT-KAERNTEN-SNAP` | Österreich · Kärnten (Netzebene 7, Sommer-Niedertarif) | Austria · Carintia (baja tensión, tarifa reducida de verano) |
| `AT-KLAGENFURT` | Österreich · Klagenfurt (Netzebene 7) | Austria · Klagenfurt (baja tensión) |
| `AT-KLAGENFURT-SNAP` | Österreich · Klagenfurt (Netzebene 7, Sommer-Niedertarif) | Austria · Klagenfurt (baja tensión, tarifa reducida de verano) |
| `AT-NOE` | Österreich · Niederösterreich (Netzebene 7) | Austria · Baja Austria (baja tensión) |
| `AT-NOE-SNAP` | Österreich · Niederösterreich (Netzebene 7, Sommer-Niedertarif) | Austria · Baja Austria (baja tensión, tarifa reducida de verano) |
| `AT-OOE` | Österreich · Oberösterreich (Netzebene 7) | Austria · Alta Austria (baja tensión) |
| `AT-OOE-SNAP` | Österreich · Oberösterreich (Netzebene 7, Sommer-Niedertarif) | Austria · Alta Austria (baja tensión, tarifa reducida de verano) |
| `AT-LINZ` | Österreich · Linz (Netzebene 7) | Austria · Linz (baja tensión) |
| `AT-LINZ-SNAP` | Österreich · Linz (Netzebene 7, Sommer-Niedertarif) | Austria · Linz (baja tensión, tarifa reducida de verano) |
| `AT-SALZBURG` | Österreich · Salzburg (Netzebene 7) | Austria · Salzburg (baja tensión) |
| `AT-SALZBURG-SNAP` | Österreich · Salzburg (Netzebene 7, Sommer-Niedertarif) | Austria · Salzburg (baja tensión, tarifa reducida de verano) |
| `AT-STEIERMARK` | Österreich · Steiermark (Netzebene 7) | Austria · Estiria (baja tensión) |
| `AT-STEIERMARK-SNAP` | Österreich · Steiermark (Netzebene 7, Sommer-Niedertarif) | Austria · Estiria (baja tensión, tarifa reducida de verano) |
| `AT-GRAZ` | Österreich · Graz (Netzebene 7) | Austria · Graz (baja tensión) |
| `AT-GRAZ-SNAP` | Österreich · Graz (Netzebene 7, Sommer-Niedertarif) | Austria · Graz (baja tensión, tarifa reducida de verano) |
| `AT-TIROL` | Österreich · Tirol (Netzebene 7) | Austria · Tirol (baja tensión) |
| `AT-TIROL-SNAP` | Österreich · Tirol (Netzebene 7, Sommer-Niedertarif) | Austria · Tirol (baja tensión, tarifa reducida de verano) |
| `AT-INNSBRUCK` | Österreich · Innsbruck (Netzebene 7) | Austria · Innsbruck (baja tensión) |
| `AT-INNSBRUCK-SNAP` | Österreich · Innsbruck (Netzebene 7, Sommer-Niedertarif) | Austria · Innsbruck (baja tensión, tarifa reducida de verano) |
| `AT-VORARLBERG` | Österreich · Vorarlberg (Netzebene 7) | Austria · Vorarlberg (baja tensión) |
| `AT-VORARLBERG-SNAP` | Österreich · Vorarlberg (Netzebene 7, Sommer-Niedertarif) | Austria · Vorarlberg (baja tensión, tarifa reducida de verano) |
| `AT-WIEN` | Österreich · Wien (Netzebene 7) | Austria · Viena (baja tensión) |
| `AT-WIEN-SNAP` | Österreich · Wien (Netzebene 7, Sommer-Niedertarif) | Austria · Viena (baja tensión, tarifa reducida de verano) |
| `AT-KLEINWALSERTAL` | Österreich · Kleinwalsertal (Netzebene 7) | Austria · Kleinwalsertal (baja tensión) |
| `AT-KLEINWALSERTAL-SNAP` | Österreich · Kleinwalsertal (Netzebene 7, Sommer-Niedertarif) | Austria · Kleinwalsertal (baja tensión, tarifa reducida de verano) |
| `EE-VORK1` | Eesti · Elektrilevi Võrk 1 (ühtlane) | Estonia · Elektrilevi Võrk 1 (tarifa única) |
| `EE-VORK2` | Eesti · Elektrilevi Võrk 2 (päev/öö) | Estonia · Elektrilevi Võrk 2 (día/noche) |
| `EE-VORK4` | Eesti · Elektrilevi Võrk 4 (päev/öö, suur kuutasu) | Estonia · Elektrilevi Võrk 4 (día/noche, cuota alta) |
| `EE-VORK5` | Eesti · Elektrilevi Võrk 5 (päev/öö + tipp) | Estonia · Elektrilevi Võrk 5 (día/noche + punta) |
| `LT-STANDARTINIS-1` | Lietuva · ESO Standartinis (viena laiko zona) | Lituania · ESO Standartinis (una franja) |
| `LT-STANDARTINIS-2` | Lietuva · ESO Standartinis (dvi laiko zonos) | Lituania · ESO Standartinis (dos franjas) |
| `LT-STANDARTINIS-4` | Lietuva · ESO Standartinis (keturios laiko zonos) | Lituania · ESO Standartinis (cuatro franjas) |
| `LT-EFEKTYVUS-1` | Lietuva · ESO Efektyvus (viena laiko zona) | Lituania · ESO Efektyvus (una franja) |
| `LT-EFEKTYVUS-2` | Lietuva · ESO Efektyvus (dvi laiko zonos) | Lituania · ESO Efektyvus (dos franjas) |
| `LT-EFEKTYVUS-4` | Lietuva · ESO Efektyvus (keturios laiko zonos) | Lituania · ESO Efektyvus (cuatro franjas) |
| `LT-NAMAI-1` | Lietuva · ESO Namai (viena laiko zona) | Lituania · ESO Namai (una franja) |
| `LT-NAMAI-2` | Lietuva · ESO Namai (dvi laiko zonos) | Lituania · ESO Namai (dos franjas) |
| `LV-PAMATA` | Latvija · Sadales tīkls Pamata-1 | Letonia · Sadales tīkls Pamata-1 |
| `LV-SPECIALAIS` | Latvija · Sadales tīkls Speciālais-1 | Letonia · Sadales tīkls Especial-1 |
| `FI-CARUNA-YLEIS` | Suomi · Caruna yleissiirto | Finlandia · Caruna general |
| `FI-CARUNA-YO` | Suomi · Caruna yösiirto | Finlandia · Caruna día/noche |
| `FI-CARUNA-KAUSI` | Suomi · Caruna kausisiirto | Finlandia · Caruna estacional |
| `FI-CARUNAESPOO-YLEIS` | Suomi · Caruna Espoo yleissiirto | Finlandia · Caruna Espoo general |
| `FI-CARUNAESPOO-YO` | Suomi · Caruna Espoo yösiirto | Finlandia · Caruna Espoo día/noche |
| `FI-CARUNAESPOO-KAUSI` | Suomi · Caruna Espoo kausisiirto | Finlandia · Caruna Espoo estacional |
| `FI-ELENIA-YLEIS` | Suomi · Elenia yleissiirto | Finlandia · Elenia general |
| `FI-ELENIA-YO` | Suomi · Elenia yösiirto | Finlandia · Elenia día/noche |
| `FI-ELENIA-KAUSI` | Suomi · Elenia vuodenaikasiirto | Finlandia · Elenia estacional |
| `FI-HELEN-YLEIS` | Suomi · Helen yleissiirto | Finlandia · Helen general (Helsinki) |
| `FI-HELEN-AIKA` | Suomi · Helen aikasiirto | Finlandia · Helen día/noche (Helsinki) |
| `FI-JSE-YLEIS` | Suomi · Järvi-Suomen Energia yleissähkö | Finlandia · Järvi-Suomen Energia general |
| `FI-JSE-YO` | Suomi · Järvi-Suomen Energia yösähkö | Finlandia · Järvi-Suomen Energia día/noche |
| `FI-JSE-KAUSI` | Suomi · Järvi-Suomen Energia vuodenaikasähkö | Finlandia · Järvi-Suomen Energia estacional |
| `FI-OULU-YLEIS` | Suomi · Oulun Energia yleissiirto | Finlandia · Oulun Energia general |
| `FI-OULU-AIKA` | Suomi · Oulun Energia aikasiirto | Finlandia · Oulun Energia día/noche |
| `IT-DOMESTICO` | Italia · Domestico (PUN orario) | Italia · Doméstico (PUN horario) |
| `FR-CU4` | France · Base (TURPE CU4) | Francia · Base (TURPE CU4) |
| `FR-MU4` | France · Heures creuses (TURPE MU4) | Francia · Horas valle (TURPE MU4) |
| `FR-LU` | France · Longue utilisation (TURPE LU) | Francia · Larga utilización (TURPE LU) |
| `SE3-ELLEVIO` | Sverige · Ellevio (SE3) | Suecia · Ellevio (SE3) |
| `SE3-VATTENFALL-E4` | Sverige · Vattenfall Enkeltariff (SE3) | Suecia · Vattenfall tarifa simple (SE3) |
| `SE3-VATTENFALL-T4` | Sverige · Vattenfall Tidstariff (SE3) | Suecia · Vattenfall tarifa horaria (SE3) |
| `SE1-VATTENFALL-E4` | Sverige · Vattenfall Enkeltariff (SE1) | Suecia · Vattenfall tarifa simple (SE1) |
| `SE1-VATTENFALL-T4` | Sverige · Vattenfall Tidstariff (SE1) | Suecia · Vattenfall tarifa horaria (SE1) |
| `SE4-EON-SYD-VILLA` | Sverige · E.ON Syd Villa 20-25 A (SE4) | Suecia · E.ON Sur vivienda 20-25 A (SE4) |
| `SE4-EON-SYD-VILLA16` | Sverige · E.ON Syd Villa 16 A (SE4) | Suecia · E.ON Sur vivienda 16 A (SE4) |
| `SE4-EON-SYD-LGH` | Sverige · E.ON Syd Lägenhet (SE4) | Suecia · E.ON Sur apartamento (SE4) |
| `SE3-EON-SYD-VILLA` | Sverige · E.ON Syd Villa 20-25 A (SE3) | Suecia · E.ON Sur vivienda 20-25 A (SE3) |
| `SE3-EON-STHLM-VILLA` | Sverige · E.ON Stockholm Villa 20-25 A (SE3) | Suecia · E.ON Estocolmo vivienda 20-25 A (SE3) |
| `SE3-EON-STHLM-VILLA16` | Sverige · E.ON Stockholm Villa 16 A (SE3) | Suecia · E.ON Estocolmo vivienda 16 A (SE3) |
| `SE3-EON-STHLM-LGH` | Sverige · E.ON Stockholm Lägenhet (SE3) | Suecia · E.ON Estocolmo apartamento (SE3) |
| `SE2-EON-NORD-VILLA` | Sverige · E.ON Nord Villa 20-25 A (SE2) | Suecia · E.ON Norte vivienda 20-25 A (SE2) |
| `BE-FLUVIUS-ANTWERPEN` | België · Fluvius Antwerpen (digitale meter) | Bélgica · Fluvius Antwerpen (contador digital) |
| `BE-FLUVIUS-HALLE-VILVOORDE` | België · Fluvius Halle-Vilvoorde (digitale meter) | Bélgica · Fluvius Halle-Vilvoorde (contador digital) |
| `BE-FLUVIUS-IMEWO` | België · Fluvius Imewo (digitale meter) | Bélgica · Fluvius Imewo (contador digital) |
| `BE-FLUVIUS-KEMPEN` | België · Fluvius Kempen (digitale meter) | Bélgica · Fluvius Kempen (contador digital) |
| `BE-FLUVIUS-LIMBURG` | België · Fluvius Limburg (digitale meter) | Bélgica · Fluvius Limburg (contador digital) |
| `BE-FLUVIUS-MIDDEN-VLAANDEREN` | België · Fluvius Midden-Vlaanderen (digitale meter) | Bélgica · Fluvius Midden-Vlaanderen (contador digital) |
| `BE-FLUVIUS-WEST` | België · Fluvius West (digitale meter) | Bélgica · Fluvius West (contador digital) |
| `BE-FLUVIUS-ZENNE-DIJLE` | België · Fluvius Zenne-Dijle (digitale meter) | Bélgica · Fluvius Zenne-Dijle (contador digital) |
| `BE-ORES` | Belgique · ORES Assets (monohoraire) | Bélgica · ORES Assets (monohorario) |
| `BE-ORES-BIHORAIRE` | Belgique · ORES Assets (bihoraire) | Bélgica · ORES Assets (bihorario) |
| `BE-ORES-IMPACT` | Belgique · ORES Assets (tarif Impact) | Bélgica · ORES Assets (tarifa Impact) |
| `BE-RESA` | Belgique · RESA (monohoraire) | Bélgica · RESA (monohorario) |
| `BE-RESA-BIHORAIRE` | Belgique · RESA (bihoraire) | Bélgica · RESA (bihorario) |
| `BE-RESA-IMPACT` | Belgique · RESA (tarif Impact) | Bélgica · RESA (tarifa Impact) |
| `BE-SIBELGA` | Belgique · Sibelga Bruxelles (monohoraire) | Bélgica · Sibelga Bruselas (monohorario) |
| `BE-SIBELGA-BIHORAIRE` | Belgique · Sibelga Bruxelles (bihoraire) | Bélgica · Sibelga Bruselas (bihorario) |
| `DE-WESTNETZ` | Deutschland · Westnetz (Niederspannung) | Alemania · Westnetz (baja tensión) |
| `DE-WESTNETZ-14A` | Deutschland · Westnetz (Niederspannung, § 14a Modul 1+3) | Alemania · Westnetz (baja tensión, § 14a módulo 3: peaje por franjas) |
| `DE-BAYERNWERK` | Deutschland · Bayernwerk Netz (Niederspannung) | Alemania · Bayernwerk Netz (baja tensión) |
| `DE-BAYERNWERK-14A` | Deutschland · Bayernwerk Netz (Niederspannung, § 14a Modul 1+3) | Alemania · Bayernwerk Netz (baja tensión, § 14a módulo 3: peaje por franjas) |
| `DE-NETZEBW` | Deutschland · Netze BW (Niederspannung) | Alemania · Netze BW (baja tensión) |
| `DE-NETZEBW-14A` | Deutschland · Netze BW (Niederspannung, § 14a Modul 1+3) | Alemania · Netze BW (baja tensión, § 14a módulo 3: peaje por franjas) |
| `DE-EDIS` | Deutschland · E.DIS Netz (Niederspannung) | Alemania · E.DIS Netz (baja tensión) |
| `DE-EDIS-14A` | Deutschland · E.DIS Netz (Niederspannung, § 14a Modul 1+3) | Alemania · E.DIS Netz (baja tensión, § 14a módulo 3: peaje por franjas) |
| `DE-AVACON` | Deutschland · Avacon Netz (Niederspannung) | Alemania · Avacon Netz (baja tensión) |
| `DE-AVACON-14A` | Deutschland · Avacon Netz (Niederspannung, § 14a Modul 1+3) | Alemania · Avacon Netz (baja tensión, § 14a módulo 3: peaje por franjas) |
| `DE-MITNETZ` | Deutschland · MITNETZ STROM (Niederspannung) | Alemania · MITNETZ STROM (baja tensión) |
| `DE-MITNETZ-14A` | Deutschland · MITNETZ STROM (Niederspannung, § 14a Modul 1+3) | Alemania · MITNETZ STROM (baja tensión, § 14a módulo 3: peaje por franjas) |
| `DE-SHNETZ` | Deutschland · Schleswig-Holstein Netz (Niederspannung) | Alemania · Schleswig-Holstein Netz (baja tensión) |
| `DE-SHNETZ-14A` | Deutschland · Schleswig-Holstein Netz (Niederspannung, § 14a Modul 1+3) | Alemania · Schleswig-Holstein Netz (baja tensión, § 14a módulo 3: peaje por franjas) |
| `DE-BERLIN` | Deutschland · Stromnetz Berlin (Niederspannung) | Alemania · Stromnetz Berlin (baja tensión) |
| `DE-BERLIN-14A` | Deutschland · Stromnetz Berlin (Niederspannung, § 14a Modul 1+3) | Alemania · Stromnetz Berlin (baja tensión, § 14a módulo 3: peaje por franjas) |
| `DE-HAMBURG` | Deutschland · Hamburger Energienetze (Niederspannung) | Alemania · Hamburger Energienetze (baja tensión) |
| `DE-EWE` | Deutschland · EWE NETZ (Niederspannung) | Alemania · EWE NETZ (baja tensión) |
| `DE-EWE-14A` | Deutschland · EWE NETZ (Niederspannung, § 14a Modul 1+3) | Alemania · EWE NETZ (baja tensión, § 14a módulo 3: peaje por franjas) |
| `CZ-CEZ-D02D` | Česko · ČEZ Distribuce D02d (domácnost, jednotarifní) | Chequia · ČEZ Distribuce D02d (hogar, tarifa única) |
| `CZ-EGD-D02D` | Česko · EG.D D02d (domácnost, jednotarifní) | Chequia · EG.D D02d (hogar, tarifa única) |
| `CZ-PRE-D02D` | Česko · PREdistribuce D02d (domácnost, jednotarifní) | Chequia · PREdistribuce D02d (hogar, tarifa única) |
| `CZ-CEZ-D61D` | Česko · ČEZ Distribuce D61d (víkendový režim) | Chequia · ČEZ Distribuce D61d (tarifa de fin de semana) |
| `CZ-EGD-D61D` | Česko · EG.D D61d (víkendový režim) | Chequia · EG.D D61d (tarifa de fin de semana) |
| `CZ-PRE-D61D` | Česko · PREdistribuce D61d (víkendový režim) | Chequia · PREdistribuce D61d (tarifa de fin de semana) |
| `PL-TAURON-G11` | Polska · Tauron Dystrybucja G11 (całodobowa) | Polonia · Tauron Dystrybucja G11 (tarifa plana) |
| `PL-TAURON-G12` | Polska · Tauron Dystrybucja G12 (dzień/noc) | Polonia · Tauron Dystrybucja G12 (día/noche) |
| `PL-TAURON-G12W` | Polska · Tauron Dystrybucja G12w (weekendy tańsze) | Polonia · Tauron Dystrybucja G12w (fines de semana baratos) |
| `PL-PGE-G11` | Polska · PGE Dystrybucja G11 (całodobowa) | Polonia · PGE Dystrybucja G11 (tarifa plana) |
| `PL-PGE-G12` | Polska · PGE Dystrybucja G12 (dzień/noc) | Polonia · PGE Dystrybucja G12 (día/noche) |
| `PL-ENEA-G11` | Polska · Enea Operator G11 (całodobowa) | Polonia · Enea Operator G11 (tarifa plana) |
| `PL-ENEA-G12` | Polska · Enea Operator G12 (dzień/noc) | Polonia · Enea Operator G12 (día/noche) |
| `PL-ENEA-G12W` | Polska · Enea Operator G12w (weekendy tańsze) | Polonia · Enea Operator G12w (fines de semana baratos) |
| `PL-ENERGA-G11` | Polska · Energa-Operator G11 (całodobowa) | Polonia · Energa-Operator G11 (tarifa plana) |
| `PL-ENERGA-G12` | Polska · Energa-Operator G12 (dzień/noc) | Polonia · Energa-Operator G12 (día/noche) |
| `PL-ENERGA-G12W` | Polska · Energa-Operator G12w (weekendy tańsze) | Polonia · Energa-Operator G12w (fines de semana baratos) |
| `PL-STOEN-G11` | Polska · Stoen Operator G11 (całodobowa) | Polonia · Stoen Operator G11 (tarifa plana) |
| `PL-STOEN-G12` | Polska · Stoen Operator G12 (dzień/noc) | Polonia · Stoen Operator G12 (día/noche) |
| `PL-STOEN-G12W` | Polska · Stoen Operator G12w (weekendy tańsze) | Polonia · Stoen Operator G12w (fines de semana baratos) |
| `NO1-ELVIA` | Norge · Elvia (NO1, privat) | Noruega · Elvia (NO1, hogares) |
| `NO1-GLITRE` | Norge · Glitre Nett (NO1, privat) | Noruega · Glitre Nett (NO1, hogares) |
| `NO2-LEDE` | Norge · Lede (NO2, privat) | Noruega · Lede (NO2, hogares) |
| `NO2-LNETT` | Norge · Lnett (NO2, privat) | Noruega · Lnett (NO2, hogares) |
| `NO3-TENSIO-TS` | Norge · Tensio TS (NO3, privat) | Noruega · Tensio TS (NO3, hogares) |
| `NO3-TENSIO-TN` | Norge · Tensio TN (NO3, privat) | Noruega · Tensio TN (NO3, hogares) |
| `NO3-LINJA` | Norge · Linja (NO3, privat) | Noruega · Linja (NO3, hogares) |
| `NO4-ARVA` | Norge · Arva (NO4, privat, sin mva) | Noruega · Arva (NO4, hogares, sin IVA) |
| `NO4-BARENTS-NETT` | Norge · Barents Nett (NO4, Finnmark, sin mva ni elavgift) | Noruega · Barents Nett (NO4, Finnmark, sin IVA ni impuesto eléctrico) |
| `NO5-BKK` | Norge · BKK Nett (NO5, privat) | Noruega · BKK Nett (NO5, hogares) |
| `IE-ELECTRIC-IRELAND-DYNAMIC` | Ireland · Electric Ireland Dynamic Price Plan (smart meter) | Irlanda · Electric Ireland precio dinámico (contador inteligente) |
| `IE-ENERGIA-SMART-TRACK` | Ireland · Energia Smart Track (smart meter) | Irlanda · Energia Smart Track (contador inteligente) |
| `IE-BORD-GAIS-SMART-DYNAMIC` | Ireland · Bord Gáis Energy Smart Dynamic (smart meter) | Irlanda · Bord Gáis Energy Smart Dynamic (contador inteligente) |
| `GR-DYNAMIC` | Ελλάδα · Δυναμικό οικιακό (έξυπνος μετρητής) | Grecia · Dinámica doméstica (contador inteligente) |
| `SI-PETROL-DINAMICNA` | Slovenija · Petrol dinamični cenik (gospodinjstvo, 15-minutni števec) | Eslovenia · Petrol precio dinámico (hogar, contador de 15 minutos) |
| `RO-RER` | România · Rețele Electrice România (casnic, contor inteligent) | Rumanía · Rețele Electrice România (hogar, contador inteligente) |
| `RO-DEER` | România · Distribuție Energie Electrică România (casnic, contor inteligent) | Rumanía · Distribuție Energie Electrică România (hogar, contador inteligente) |
| `RO-DEO` | România · Distribuție Energie Oltenia (casnic, contor inteligent) | Rumanía · Distribuție Energie Oltenia (hogar, contador inteligente) |
| `RO-DELGAZ` | România · Delgaz Grid (casnic, contor inteligent) | Rumanía · Delgaz Grid (hogar, contador inteligente) |
| `LU-ENOVOS-DYNAMIC` | Luxembourg · dynamic naturstroum Enovos (ménages, compteur Smarty) | Luxemburgo · dynamic naturstroum de Enovos (hogares, contador Smarty) |
| `HU-MVM-D` | Magyarország · MVM Next „D” árszabás (lakossági, a kedvezményes sávhatár felett) | Hungría · MVM Next tarifa «D» (hogar, por encima del tramo bonificado) |
| `SK-ZSD-D1` | Slovensko · Dynamická cena ZSE, distribúcia ZSD (domácnosť, sadzba D1) | Eslovaquia · Precio dinámico ZSE, distribución ZSD (hogar, tarifa D1) |
| `SK-ZSD-D2` | Slovensko · Dynamická cena ZSE, distribúcia ZSD (domácnosť, sadzba D2) | Eslovaquia · Precio dinámico ZSE, distribución ZSD (hogar, tarifa D2) |
| `SK-SSD-D1` | Slovensko · Dynamická cena ZSE, distribúcia SSD (domácnosť, sadzba D1) | Eslovaquia · Precio dinámico ZSE, distribución SSD (hogar, tarifa D1) |
| `SK-SSD-D2` | Slovensko · Dynamická cena ZSE, distribúcia SSD (domácnosť, sadzba D2) | Eslovaquia · Precio dinámico ZSE, distribución SSD (hogar, tarifa D2) |

`product` (opcional): `indexada` (por defecto) o `indexada_con_ajustes` (incluye también los costes de ajuste
del sistema en 3.0TD y 6.1TD). En España también:

- `pvpc` (solo 2.0TD): PVPC oficial de Red Eléctrica (se publica ~20:15 del día anterior). En
  `/v1/prices/forecast`, los días sin publicar se **estiman** a partir del precio del mercado (`forecast: true`,
  con `rango_eur_kwh`): mañana desde ~13:00 con el mercado ya publicado y los días siguientes con el previsto.
  Error medio por hora: ~1–1,7 c€/kWh con el mercado publicado y ~2 c€/kWh con el previsto (1–5 días); `official_until`
  es el último día con PVPC oficial.
- `omie`: precio del mercado diario de España en €/kWh (sin peajes, cargos ni pérdidas), oficial y previsto.

```
GET /v1/prices/forecast?tariff=2.0TD&product=pvpc&days=7
```

### Rutas por fecha (compatibles con flujos Node-RED existentes)

`TU_ID` es un identificador libre de tu instalación.

| Ruta | Contenido |
|---|---|
| `/TU_ID/indexada/AAAA-MM-DD/` | Horario 2.0TD (`/3/` para 3.0TD, `/6/` para 6.1TD) |
| `/TU_ID/indexada/AAAA-MM/` | Medias diarias del mes |
| `/TU_ID/indexada/AAAA/` | Medias mensuales del año |
| `/TU_ID/omie/AAAA-MM-DD/` | Mercado diario, €/kWh |
| `/TU_ID/pvpc/AAAA-MM-DD/` | PVPC 2.0TD, €/kWh |

Campos: `costeConsumo`, `costePeaje`, `pagoVertido`, `perdidas`, `periodo`, `fecha`, `hora`.

## Ejemplos

| Entorno | Archivo |
|---|---|
| curl | [examples/curl.sh](examples/curl.sh) |
| Python | [examples/python/precios.py](examples/python/precios.py) |
| JavaScript (Node 18+ / navegador) | [examples/javascript/precios.mjs](examples/javascript/precios.mjs) |
| Home Assistant | [examples/home-assistant/sensor.yaml](examples/home-assistant/sensor.yaml) |
| ¿Cargar hoy o esperar? (Python) | [examples/python/cargar_hoy_o_esperar.py](examples/python/cargar_hoy_o_esperar.py) |
| ¿Cargar hoy o esperar? (Home Assistant) | [examples/home-assistant/prevision.yaml](examples/home-assistant/prevision.yaml) |
| Node-RED | [examples/node-red/flow.json](examples/node-red/flow.json) |

## Novedades

- **25-dic-2026** · **Previsión más ajustada en Navidad**: fuera de España y Portugal, los precios previstos para los días
  laborables de la semana de Navidad salían demasiado altos y ya tienen en cuenta que se consume menos. No cambia el
  formato de `/v1/prices/forecast`.
- **24-dic-2026** · **Previsión en los 24 países**: `/v1/prices/forecast` da los próximos días hora a hora, con su rango y
  con y sin impuestos, en todas las tarifas (antes, en 8 países), y la web de cada país tiene la sección de próximos días.
  `/v1/countries` lo indica con `forecast: true`. Fuera de España y Portugal se usa la meteorología de ECMWF. En las zonas
  nuevas el error es todavía una estimación; se irá ajustando con los precios reales.
- **24-dic-2026** · **Tarifas de 2027**: cargadas ya las tarifas de red e impuestos publicados para 2027 en Portugal, Países
  Bajos, Bélgica, Alemania, Austria, Estonia, Letonia, Lituania, Suecia, Finlandia, Noruega, Chequia, Polonia, Grecia,
  Eslovenia, Rumanía, Hungría, Luxemburgo y Eslovaquia; se aplican solas desde su fecha. En España e Italia se añadirán en cuanto se
  publiquen, y en Alemania faltan las de cinco distribuidoras (Westnetz, Bayernwerk, E.DIS, Avacon y SH Netz).
- **24-dic-2026** · **Correcciones**: impuesto eléctrico de Estonia (0,0021 €/kWh; la subida prevista para mayo de 2026 se
  anuló) y precio de Bord Gáis (Irlanda) desde el 9-oct-2026.
- **8-dic-2026** · **Chequia, Polonia, Noruega, Irlanda, Grecia, Eslovenia, Rumanía, Luxemburgo, Hungría y
  Eslovaquia**: precio por hora de un contrato dinámico con la red de cada distribuidor, con y sin impuestos, en la
  API y en la web de cada país en su idioma (`/cz/`, `/pl/`, `/no/`, `/ie/`, `/gr/`, `/si/`, `/ro/`, `/lu/`,
  `/hu/`, `/sk/`), con la moneda local donde no se usa el euro. Ya son 24 países y 155 tarifas.
- **8-dic-2026** · **España, excedentes de autoconsumo**: cada hora trae también `venta_eur_kwh`, el precio de
  venta de los excedentes. Con `product=pvpc` es el precio oficial de excedentes de Red Eléctrica; en la indexada,
  el precio de venta de mercado.

- **6-dic-2026** · **Alemania y Bélgica**: precio por hora de un contrato dinámico con la red de cada
  distribuidora (10 grandes Netzbetreiber en Alemania, con la variante § 14a Modul 3; Fluvius, ORES, RESA y Sibelga
  en Bélgica), con y sin impuestos, para hoy y mañana, y previsión de los próximos días con su rango
  (`/v1/prices/forecast`). Webs en alemán (`/de/`) y neerlandés (`/be/`). Error medio por hora de la previsión del
  mercado a 1–8 días: Alemania ~29–48 €/MWh y Bélgica ~28–48, frente a 57–62 repitiendo la última semana.

- **6-dic-2026** · **Previsión en Países Bajos**: `/v1/prices/forecast?tariff=NL` (y `NL-SCHIJF3/4/5`) da los
  próximos días del contrato dinámico con su rango, y la web `/nl/` tiene la sección «Komende dagen». Se calcula con la
  previsión meteorológica de ECMWF en Países Bajos y Alemania (el precio holandés va muy ligado al alemán). Error medio
  por hora en el precio de mercado a 1–8 días: ~29–49 €/MWh, frente a 57 repitiendo la última semana (probado con la
  previsión meteorológica tal como se emitió).

- **5-dic-2026** · **PVPC y mercado OMIE en la previsión**: nuevos productos `pvpc` (2.0TD) y `omie`. Con
  `product=pvpc`, `/v1/prices/forecast` da el PVPC de mañana **estimado desde las 13:00**, antes de que Red Eléctrica
  publique el oficial (~20:15), y la previsión de los días siguientes, con su rango; con `product=omie`, el precio del
  mercado diario oficial y previsto. Mismo formato de hora que el resto de precios.

- **29-nov-2026** · **Previsión mejorada y hora a hora en la web**: mañana (antes de publicarse) y los dos días
  siguientes se ven hora a hora con su rango probable. La previsión usa ahora un modelo por cada día de antelación con
  el precio del último día oficial, y el rango (`rango_eur_kwh`, `rango_con_impuestos_eur_kwh`) se calcula con los
  errores reales: el precio real cae dentro en unas 8 de cada 10 horas. Error medio por hora en el precio de mercado
  a 1–8 días: España ~24–34 €/MWh, Italia ~17–30, Francia ~33–57 (probado con la previsión meteorológica tal como se
  emitió).

- **28-nov-2026** · **Impuestos en todos los países**: cada hora (oficial o prevista) trae el precio sin impuestos y
  el precio final con impuesto eléctrico e IVA del país en esa fecha (`compra_con_impuestos_eur_kwh`); la previsión
  trae también `rango_con_impuestos_eur_kwh`. En la web, botón «Sin impuestos / Con impuestos» en los 12 idiomas.
  Francia, Suecia, Finlandia e Italia: la accise, energiskatt y sähkövero pasan de `compra_eur_kwh` a los impuestos.

- **28-nov-2026** · **¿Cargar hoy o esperar?** Previsión del precio hora a hora hasta 9 días en España, Portugal, Francia e
  Italia (`/v1/prices/forecast`, con banda de error), a partir de las previsiones de demanda, eólica y solar de Red
  Eléctrica (y de la previsión meteorológica de ECMWF en Francia e Italia). En la web, sección «Próximos días» con el día más barato.

- **24-nov-2026** · **Francia, Suecia y Finlandia**: precios por hora con peajes e impuestos de cada país, en la
  API y en la web (`/fr/`, `/se/`, `/fi/`, cada una en su idioma; Suecia en öre/kWh). Nuevo `GET /v1/countries`
  para saber qué países hay y sus tarifas.
- **24-nov-2026** · **Italia**: precio por hora indexado al PUN con transporte, oneri y accise, en la
  API (`IT-DOMESTICO`) y en la web en italiano (`/it/`). 104 tarifas en 12 países.

- **23-nov-2026** · **Nuevo dominio** `electricityprices.v2charge.com` (el anterior sigue funcionando para la API).
  **Web para todos los países**, cada una en su idioma: Dinamarca (`/dk/`, con selector de distribuidora y precios
  en øre/kWh), Austria (`/at/`, zona de red y Sommer-Niedertarif), Estonia (`/ee/`), Lituania (`/lt/`) y Letonia
  (`/lv/`), además de España, Portugal y Países Bajos. Selector de país en la cabecera.

- **26-oct-2026** · **Dinamarca, Estonia, Letonia, Lituania y Austria**: precio por hora con peajes y cargos de cada
  país (71 tarifas en total). En Dinamarca los peajes de cada distribuidor se actualizan solos cada día.
- **26-oct-2026** · **Países Bajos para empresas**: tarifas por tramo de consumo anual (`NL-SCHIJF3`,
  `NL-SCHIJF4`, `NL-SCHIJF5`). Nuevo `catalog` en `/v1/tariffs` con el nombre de cada tarifa para apps.
- **26-oct-2026** · **Países Bajos**: precio por hora del contrato dinámico (`tariff=NL`), sin impuestos y con
  energiebelasting y btw, para hoy y mañana. Web en neerlandés en `/nl/`.
- **25-oct-2026** · **Portugal, más potencia**: BTN de 27,6 a 41,4 kVA (`PT-TRI-41`), BTE (`PT-BTE`) y media
  tensión (`PT-MT`), con sus periodos tetra-horários y festivos nacionales. BTE y MT están en la web portuguesa
  y se marcan como estimación hasta contrastarlos con precios de una comercializadora.
- **25-oct-2026** · **Portugal**: precios de hoy y mañana para BTN (simples, bi-horária y tri-horária, ciclo
  diario y semanal) en la API y en la web, que ahora está también en portugués y elige idioma según el navegador.

- **25-oct-2026** · Precio todavía más ajustado en las tres tarifas, también para los periodos de invierno.
  Nuevo campo `perdidas_pct` en cada hora y nuevo producto `indexada_con_ajustes`.
- **25-oct-2026** · Límite ampliado a 30 peticiones por minuto por IP.
- **25-oct-2026** · Web: precio de ahora destacado, próximas horas y vista de lista en el móvil.
- **13-oct-2026** · Lanzamiento: precios de hoy y mañana para 2.0TD, 3.0TD y 6.1TD, API pública y rutas por fecha.

## Fuentes

Datos oficiales de OMIE, Red Eléctrica (ESIOS), CNMC y el Ministerio para la Transición Ecológica; para
Portugal, OMIE, ERSE y E-REDES; para Países Bajos, ENTSO-E Transparency Platform (con EnergyZero como respaldo)
y Belastingdienst; Alemania, ENTSO-E (con Energy-Charts del Fraunhofer ISE como respaldo), los Preisblätter de
los Netzbetreiber y netztransparenz.de; Bélgica, ENTSO-E, Vlaamse Nutsregulator, CWaPE, Brugel y FOD Financiën; Dinamarca, Energinet (DataHub); Estonia, Elektrilevi y Elering; Letonia, Sadales tīkls y AST;
Lituania, ESO y VERT; Austria, E-Control; Francia, CRE (TURPE 7) y ENTSO-E; Suecia, Skatteverket y las
distribuidoras (Ellevio, Vattenfall Eldistribution, E.ON Energidistribution); Finlandia, Verohallinto y las
distribuidoras (Caruna, Elenia, Helen Sähköverkko, Järvi-Suomen Energia, Oulun Energia); Italia, Gestore dei
Mercati Energetici S.p.A. (PUN Index GME), ARERA y Agenzia delle Dogane e dei Monopoli.
Chequia, ERÚ y los distribuidores (ČEZ Distribuce, EG.D, PREdistribuce); Polonia, URE y los operadores (Tauron, PGE,
Enea, Energa, Stoen); Noruega, NVE y los gestores de red; Irlanda, CRU y ESB Networks; Grecia, RAAEY y HEDNO;
Eslovenia, AGEN-RS, SODO y ELES; Rumanía, ANRE y los distribuidores; Luxemburgo, ILR y Creos; Hungría, MEKH;
Eslovaquia, los distribuidores (ZSD, SSD). Mercado diario por cuarto de hora: ENTSO-E Transparency Platform
y, como respaldo, Energy-Charts del Fraunhofer ISE; tipo de cambio del BCE.

## Aviso

Precios orientativos, sin impuestos y con impuestos (sin términos fijos). Cada comercializadora aplica sus propios coeficientes:
el precio de tu factura puede variar. Por seguridad y control de uso, la API registra la IP y las peticiones
durante 31 días.

---

Un servicio de **[V2C](https://v2charge.com/es/)** · Contacto: info@v2charge.com
