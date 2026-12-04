# Domicílios com paredes de alvenaria

**Fonte:** [Censo Demográfico 2022 - Amostra - IBGE](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Microdados_e_Areas_de_Ponderacao/), microdados de acesso controlado\
**Ano:** 2022\
**Unidade territorial:** área de ponderação e município\
**Repositório de tratamento e processamento de dados:** https://gilandrade.github.io/cn22-amo/ \
**Página do tema:** [Domicílios | amo01](https://gilandrade.github.io/cn22-amo/r/cn22_amo01_domicilios.html)

| Variável | Unidade de medida | Cálculo |
|----------|-------------------|---------|
| **[Domicílios com paredes de alvenaria: Alvenaria ou taipa revestida (principal)](https://gilandrade.github.io/cn22-amo/r/cn22_amo01_domicilios.html#dicionário-de-indicadores-produzidos)** | % dos domicílios particulares permanentes ocupados | $\dfrac{\sum_{i \in U} w_i\,\mathbf{1}(\mathrm{D0210}_i \in \{1, 2\})}{\sum_{i \in U} w_i}$ |

### 📊 Variáveis do questionário da amostra

| Variável | Descrição |
|----------|-----------|
| `D0210` | Material das paredes do domicílio, categoria |

---

## Detalhamento das variáveis

### 📊 Alvenaria ou taipa revestida (principal)

**ID da variável:** `pct_alvenaria`\
**Unidade de medida:** % dos domicílios particulares permanentes ocupados

**Cálculo:** $\dfrac{\sum_{i \in U} w_i\,\mathbf{1}(\mathrm{D0210}_i \in \{1, 2\})}{\sum_{i \in U} w_i}$

O indicador mostra a porcentagem de domicílios particulares permanentes ocupados (`D0130 = 01`) com paredes externas de alvenaria, com ou sem revestimento, ou de taipa com revestimento (`D0210` = 1 ou 2), por área de ponderação e município, segundo a amostra do Censo Demográfico 2022 do IBGE.

**Exemplo**:
> No município de Porto Velho (RO), 88,6% dos domicílios particulares permanentes ocupados têm paredes de alvenaria ou de taipa revestida em 2022.


---

## Detalhamento metodológico

-   **Universo:** domicílios particulares permanentes ocupados (`D0130 = 01`).
-   **Adensamento:** `D0240`, moradores por dormitório, em quatro faixas (1; mais de 1 até 2; mais de 2 até 3; mais de 3).
-   **Paredes de alvenaria:** alvenaria ou taipa com revestimento e alvenaria sem revestimento (`D0210` 1 ou 2).
-   **Água por rede geral:** rede geral como forma principal de abastecimento (`D0260 = 1`). `D0290` (acesso à rede) só é perguntada quando a forma principal é outra e não serve para este indicador.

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

- [Domicílios | amo01](https://gilandrade.github.io/cn22-amo/r/cn22_amo01_domicilios.html)
- [Censo 2022 - Microdados da Amostra (repositório de processamento)](https://gilandrade.github.io/cn22-amo/)
- [Microdados e áreas de ponderação do Censo 2022 (IBGE)](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Microdados_e_Areas_de_Ponderacao/)
