# Domiciliar per capita

**Fonte:** [Censo Demográfico 2022 - Amostra - IBGE](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Microdados_e_Areas_de_Ponderacao/), microdados de acesso controlado\
**Ano:** 2022\
**Unidade territorial:** área de ponderação e município\
**Repositório de tratamento e processamento de dados:** https://gilandrade.github.io/cn22-amo/ \
**Página do tema:** [Rendimento | amo10](https://gilandrade.github.io/cn22-amo/r/cn22_amo10_rendimento.html)

| Variável | Unidade de medida | Cálculo |
|----------|-------------------|---------|
| **[Domiciliar per capita: Domiciliar per capita (média) (principal)](https://gilandrade.github.io/cn22-amo/r/cn22_amo10_rendimento.html#dicionário-de-indicadores-produzidos)** | R\$ por morador (jul/2022) | $\dfrac{\sum_{i \in U} w_i\,\mathrm{D0360}_i}{\sum_{i \in U} w_i}$ |
| **[Domiciliar per capita: Domiciliar per capita (mediana)](https://gilandrade.github.io/cn22-amo/r/cn22_amo10_rendimento.html#dicionário-de-indicadores-produzidos)** | R\$ por morador (jul/2022) | $\operatorname{mediana}_w \{\mathrm{D0360}_i : i \in U\}$ |

### 📊 Variáveis do questionário da amostra

| Variável | Descrição |
|----------|-----------|
| `D0360` | Rendimento domiciliar per capita |

---

## Detalhamento das variáveis

### 📊 Domiciliar per capita (média) (principal)

**ID da variável:** `renda_dom_media`\
**Unidade de medida:** R\$ por morador (jul/2022)

**Cálculo:** $\dfrac{\sum_{i \in U} w_i\,\mathrm{D0360}_i}{\sum_{i \in U} w_i}$

O indicador mostra a média do rendimento domiciliar per capita (`D0360`) dos domicílios particulares permanentes ocupados (`D0130 = 01`) com rendimento informado, ponderada pelos domicílios, em reais de julho de 2022, por área de ponderação e município, segundo a amostra do Censo Demográfico 2022 do IBGE.

**Exemplo**:
> No município de Curitiba (PR), o rendimento domiciliar per capita médio é de R\$ 3.570 em 2022.


### 📊 Domiciliar per capita (mediana)

**ID da variável:** `renda_dom_mediana`\
**Unidade de medida:** R\$ por morador (jul/2022)

**Cálculo:** $\operatorname{mediana}_w \{\mathrm{D0360}_i : i \in U\}$

O indicador mostra a mediana do rendimento domiciliar per capita (`D0360`) dos domicílios particulares permanentes ocupados (`D0130 = 01`) com rendimento informado, ponderada pelos domicílios, em reais de julho de 2022, por área de ponderação e município, segundo a amostra do Censo Demográfico 2022 do IBGE. Por área de ponderação, é a mediana ponderada dos microdados; por município, é interpolada na distribuição do rendimento em faixas somada das áreas de ponderação.

**Exemplo**:
> No município de Recife (PE), metade dos domicílios tem rendimento domiciliar per capita de até R\$ 1.200 em 2022.


---

## Detalhamento metodológico

-   **Rendimento domiciliar per capita** (`D0360`): universo de domicílios particulares permanentes ocupados (`D0130 = 01`).
-   **Rendimento do trabalho** (`P1080`): pessoas de 10 anos ou mais, ocupadas, com rendimento de trabalho.
-   A mediana exige os valores individuais por AP: com 14.270 áreas, a etapa de mediana traz para a memória só três colunas (`geo`, valor, peso) por vez.
-   **Faixas de renda para a GeoReDUS:** a mediana não se soma de AP para município, mas a distribuição em faixas sim. A GeoReDUS recebe, por AP, a distribuição em faixas (com o sigilo do BME) e interpola a mediana municipal na distribuição somada. Como a renda declarada se amontoa em valores redondos e no salário mínimo, cada um desses valores (`PONTOS_RENDA`, em `config.R`) é uma faixa de um valor só; a seção 4.1 mede o erro contra a mediana municipal exata.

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

- [Rendimento | amo10](https://gilandrade.github.io/cn22-amo/r/cn22_amo10_rendimento.html)
- [Censo 2022 - Microdados da Amostra (repositório de processamento)](https://gilandrade.github.io/cn22-amo/)
- [Microdados e áreas de ponderação do Censo 2022 (IBGE)](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Microdados_e_Areas_de_Ponderacao/)
