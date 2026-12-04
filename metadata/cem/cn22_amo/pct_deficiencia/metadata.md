# Pessoas com deficiência

**Fonte:** [Censo Demográfico 2022 - Amostra - IBGE](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Microdados_e_Areas_de_Ponderacao/), microdados de acesso controlado\
**Ano:** 2022\
**Unidade territorial:** área de ponderação e município\
**Repositório de tratamento e processamento de dados:** https://gilandrade.github.io/cn22-amo/ \
**Página do tema:** [Deficiência | amo06](https://gilandrade.github.io/cn22-amo/r/cn22_amo06_deficiencia.html)

| Variável | Unidade de medida | Cálculo |
|----------|-------------------|---------|
| **[Pessoas com deficiência: Com deficiência (principal)](https://gilandrade.github.io/cn22-amo/r/cn22_amo06_deficiencia.html#dicionário-de-indicadores-produzidos)** | % das pessoas de 2 anos ou mais | $\dfrac{\sum_{i \in U} w_i\,\mathbf{1}(\mathrm{P0470}_i = 1)}{\sum_{i \in U} w_i}$ |
| **[Pessoas com deficiência: Diagnóstico de autismo](https://gilandrade.github.io/cn22-amo/r/cn22_amo06_deficiencia.html#dicionário-de-indicadores-produzidos)** | % das pessoas com a pergunta respondida | $\dfrac{\sum_{i \in U} w_i\,\mathbf{1}(\mathrm{P1200}_i = 1)}{\sum_{i \in U} w_i}$ |

### 📊 Variáveis do questionário da amostra

| Variável | Descrição |
|----------|-----------|
| `P0470` | Variável indicadora da Existência de Deficiência |
| `P1200` | Existência de diagnóstico de autismo por profissional de saúde |

---

## Detalhamento das variáveis

### 📊 Com deficiência (principal)

**ID da variável:** `pct_deficiencia`\
**Unidade de medida:** % das pessoas de 2 anos ou mais

**Cálculo:** $\dfrac{\sum_{i \in U} w_i\,\mathbf{1}(\mathrm{P0470}_i = 1)}{\sum_{i \in U} w_i}$

O indicador mostra a porcentagem de pessoas com deficiência (`P0470 = 1`), entre as pessoas de 2 anos ou mais (`P0470` diferente de 9), por área de ponderação e município, segundo a amostra do Censo Demográfico 2022 do IBGE.

**Exemplo**:
> No município de Belém (PA), 8,5% das pessoas de 2 anos ou mais têm deficiência em 2022.


### 📊 Diagnóstico de autismo

**ID da variável:** `pct_autismo`\
**Unidade de medida:** % das pessoas com a pergunta respondida

**Cálculo:** $\dfrac{\sum_{i \in U} w_i\,\mathbf{1}(\mathrm{P1200}_i = 1)}{\sum_{i \in U} w_i}$

O indicador mostra a porcentagem de pessoas com diagnóstico de autismo feito por profissional de saúde (`P1200 = 1`), entre as que têm a pergunta respondida, por área de ponderação e município, segundo a amostra do Censo Demográfico 2022 do IBGE.

**Exemplo**:
> No município de Cuiabá (MT), 1,6% das pessoas têm diagnóstico de autismo em 2022.


---

## Detalhamento metodológico

-   **Universo:** pessoas com 2 anos ou mais de idade.
-   **Pessoa com deficiência** (`P0470 = 1`): variável-síntese do IBGE — tem “não consegue de modo algum” ou “muita dificuldade” em pelo menos uma das quatro funções (enxergar, ouvir, andar, funções mentais).
-   **Diagnóstico de autismo** (`P1200 = 1`): diagnosticado por profissional de saúde, sem recorte de idade no questionário.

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

- [Deficiência | amo06](https://gilandrade.github.io/cn22-amo/r/cn22_amo06_deficiencia.html)
- [Censo 2022 - Microdados da Amostra (repositório de processamento)](https://gilandrade.github.io/cn22-amo/)
- [Microdados e áreas de ponderação do Censo 2022 (IBGE)](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Microdados_e_Areas_de_Ponderacao/)
