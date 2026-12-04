# Modo de transporte para o trabalho

**Fonte:** [Censo Demográfico 2022 - Amostra - IBGE](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Microdados_e_Areas_de_Ponderacao/), microdados de acesso controlado\
**Ano:** 2022\
**Unidade territorial:** área de ponderação e município\
**Repositório de tratamento e processamento de dados:** https://gilandrade.github.io/cn22-amo/ \
**Página do tema:** [Deslocamento | amo11](https://gilandrade.github.io/cn22-amo/r/cn22_amo11_deslocamento.html)

| Variável | Unidade de medida | Cálculo |
|----------|-------------------|---------|
| **[Modo de transporte para o trabalho: Transporte coletivo (principal)](https://gilandrade.github.io/cn22-amo/r/cn22_amo11_deslocamento.html#dicionário-de-indicadores-produzidos)** | % dos trabalhadores com meio de transporte informado | $\dfrac{\sum_{i \in U} w_i\,\mathbf{1}(\mathrm{P1170}_i \in \{08, 09, 10\})}{\sum_{i \in U} w_i}$ |
| **[Modo de transporte para o trabalho: A pé ou de bicicleta](https://gilandrade.github.io/cn22-amo/r/cn22_amo11_deslocamento.html#dicionário-de-indicadores-produzidos)** | % dos trabalhadores com meio de transporte informado | $\dfrac{\sum_{i \in U} w_i\,\mathbf{1}(\mathrm{P1170}_i \in \{01, 02\})}{\sum_{i \in U} w_i}$ |

### 📊 Variáveis do questionário da amostra

| Variável | Descrição |
|----------|-----------|
| `P1160` | Retorna do trabalho para casa 3 dias ou mais na semana, categoria |
| `P1170` | Meios de transporte de deslocamento para o local de trabalho da pessoa, categoria |

---

## Detalhamento das variáveis

### 📊 Transporte coletivo (principal)

**ID da variável:** `pct_coletivo`\
**Unidade de medida:** % dos trabalhadores com meio de transporte informado

**Cálculo:** $\dfrac{\sum_{i \in U} w_i\,\mathbf{1}(\mathrm{P1170}_i \in \{08, 09, 10\})}{\sum_{i \in U} w_i}$

O indicador mostra a porcentagem de trabalhadores que vão ao trabalho de ônibus, BRT, trem ou metrô (`P1170` = 08, 09 ou 10), entre os que voltam para casa 3 dias ou mais por semana (`P1160 = 1`) e informaram o meio de transporte (`P1170` diferente de 99), por área de ponderação e município, segundo a amostra do Censo Demográfico 2022 do IBGE.

**Exemplo**:
> No município do Rio de Janeiro (RJ), 49,0% dos trabalhadores vão ao trabalho de transporte coletivo em 2022.


### 📊 A pé ou de bicicleta

**ID da variável:** `pct_ativo`\
**Unidade de medida:** % dos trabalhadores com meio de transporte informado

**Cálculo:** $\dfrac{\sum_{i \in U} w_i\,\mathbf{1}(\mathrm{P1170}_i \in \{01, 02\})}{\sum_{i \in U} w_i}$

O indicador mostra a porcentagem de trabalhadores que vão ao trabalho a pé ou de bicicleta (`P1170` = 01 ou 02), entre os que voltam para casa 3 dias ou mais por semana (`P1160 = 1`) e informaram o meio de transporte (`P1170` diferente de 99), por área de ponderação e município, segundo a amostra do Censo Demográfico 2022 do IBGE.

**Exemplo**:
> No município de Macapá (AP), 26,4% dos trabalhadores vão ao trabalho a pé ou de bicicleta em 2022.


---

## Detalhamento metodológico

-   **Trabalhadores que se deslocam:** ocupados de 10 anos ou mais que trabalham fora do domicílio e voltam para casa 3 dias ou mais por semana (`P1160 = 1`). É o universo das Tabelas 10.2 e 10.3.
-   **Meio principal** (`P1170`), em quatro grupos:
    -   transporte coletivo: ônibus, BRT, trem ou metrô (08, 09, 10);
    -   automóvel e táxi (05, 06);
    -   moto e mototáxi (03, 04);
    -   a pé e bicicleta (01, 02). O código 99 (ignorado) sai do denominador.
-   **Tempo:** `P1190` em minutos, só com tempo informado (`P1180` de 1 a 7). “Mais de 1 hora” corresponde a `P1180` de 5 a 7.
-   **Trabalha em outro município:** `P1120 = 3`, entre os ocupados de 10 anos ou mais (`P0960 = 1`).
-   **Fluxos entre municípios** (só com o controlado): o Censo traz o destino só por município, `P1140` para o trabalho (com `P1120 = 3`) e `P0820` para a escola (com `P0800 = 2`), então não existe fluxo entre áreas de ponderação. Quem trabalha no próprio município, em casa ou fora (`P1120` = 1 ou 2), ou estuda nele (`P0800 = 1`) forma o par interno, do município para ele mesmo. Quem trabalha ou estuda no exterior ou em mais de um município (`P1120` = 4 ou 5; `P0800 = 3`) fica de fora. Na GeoReDUS, os fluxos são somados por par de municípios; cada município é um ponto no seu centro populacional, e os pontos se agrupam por UF e regiões do IBGE ao afastar o mapa.

---

## Estimativas publicadas na GeoReDUS

Os indicadores dos dicionários das páginas de tema são publicados na plataforma GeoReDUS por área de ponderação e por município. As regras abaixo valem para todos eles.

-   **Fonte:** IBGE, Censo Demográfico 2022, microdados da amostra de acesso controlado, obtidos mediante cadastro e termo de compromisso com o IBGE. A tabulação é do CEM/USP, neste repositório.
-   **Peso amostral:** cada registro entra com o peso da versão de acesso controlado: `D0111` nos domicílios, `P0111` nas pessoas, `F0111` nas famílias e `M0111` nos óbitos. Nas fórmulas dos dicionários, $w_i$ é esse peso, $U$ é o universo do indicador e $\mathbf{1}(\cdot)$ vale 1 quando a condição é verdadeira e 0 quando não é.
-   **Área de ponderação (AP):** é o menor recorte em que o IBGE expande a amostra. São 14.270 APs no país; os municípios pequenos têm uma só, que coincide com o município.
-   **Município:** a GeoReDUS recebe, por AP, o numerador e o denominador de cada indicador e soma os dois antes de dividir. A mediana não se soma: por município, ela é interpolada na distribuição do rendimento em faixas somada das APs, e os municípios com uma só AP usam a mediana exata da área.
-   **Sigilo:** estimativas expandidas menores que 3 são suprimidas pelo critério do tabulador BME do IBGE, com supressão complementar na mesma linha e coluna, para impedir a dedução por diferença. No município, as APs suprimidas ficam fora da soma, e o valor pode diferir um pouco da estimativa direta do município. Nos fluxos, os pares de municípios suprimidos ficam de fora.

---

## Referências

-   IBGE. [Notas metodológicas 02/2026: Metodologia de construção das Áreas de Ponderação](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Microdados_e_Areas_de_Ponderacao/Documentacao/Notas%20metodol%C3%B3gicas/Notas%20metodol%C3%B3gicas%2002-2026%20-%20Metodologia%20de%20constru%C3%A7%C3%A3o%20das%20%C3%81reas%20de%20Pondera%C3%A7%C3%A3o.pdf).
-   IBGE. [Notas metodológicas 03/2026: Controle estatístico de confidencialidade dos microdados do CD2022](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Microdados_e_Areas_de_Ponderacao/Documentacao/Notas%20metodol%C3%B3gicas/Notas%20metodol%C3%B3gicas%2003-2026%20-%20Controle%20estat%C3%ADstico%20de%20confidencialidade%20dos%20microdados%20do%20CD2022.pdf).
-   IBGE. [Notas metodológicas 04/2026: Processo de expansão da amostra dos resultados definitivos do CD2022](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Microdados_e_Areas_de_Ponderacao/Documentacao/Notas%20metodol%C3%B3gicas/Notas%20metodol%C3%B3gicas%2004-2026%20-%20Processo%20de%20expans%C3%A3o%20da%20amostra%20dos%20resultados%20definitivos%20do%20CD2022.pdf).
-   IBGE. [Notas metodológicas 05/2026: Microdados da amostra do CD2022](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Microdados_e_Areas_de_Ponderacao/Documentacao/Notas%20metodol%C3%B3gicas/Notas%20metodol%C3%B3gicas%2005-2026%20-%20Microdados%20da%20amostra%20do%20CD2022.pdf).
-   IBGE. [Notas metodológicas 06/2026: Classificação dos grupos de religiões adotada na divulgação dos microdados da amostra](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Microdados_e_Areas_de_Ponderacao/Documentacao/Notas%20metodol%C3%B3gicas/Notas%20metodol%C3%B3gicas%2006-2026%20-%20Classifica%C3%A7%C3%A3o%20dos%20grupos%20de%20religi%C3%B5es%20adotada%20na%20divulga%C3%A7%C3%A3o%20dos%20microdados%20da%20amostra.pdf).

### 🔗 Links

- [Deslocamento | amo11](https://gilandrade.github.io/cn22-amo/r/cn22_amo11_deslocamento.html)
- [Censo 2022 - Microdados da Amostra (repositório de processamento)](https://gilandrade.github.io/cn22-amo/)
- [Microdados e áreas de ponderação do Censo 2022 (IBGE)](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Microdados_e_Areas_de_Ponderacao/)
