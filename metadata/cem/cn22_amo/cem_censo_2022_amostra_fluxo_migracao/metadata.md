# Fluxos migratórios

**Fonte:** [Censo Demográfico 2022 - Amostra - IBGE](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Microdados_e_Areas_de_Ponderacao/), microdados de acesso controlado\
**Ano:** 2022\
**Unidade territorial:** área de ponderação e município\
**Repositório de tratamento e processamento de dados:** https://gilandrade.github.io/cn22-amo/ \
**Página do tema:** [Migração | amo07](https://gilandrade.github.io/cn22-amo/r/cn22_amo07_migracao.html)

| Variável | Unidade de medida | Cálculo |
|----------|-------------------|---------|
| **[Fluxos migratórios (principal)](https://gilandrade.github.io/cn22-amo/r/cn22_amo07_migracao.html#dicionário-de-indicadores-produzidos)** | pessoas | $F_{o,d} = \sum_{i \in U} w_i\,\mathbf{1}(\mathrm{P0620}_i = o)\,\mathbf{1}(\mathrm{P0080}_i = d)$ |

### 📊 Variáveis do questionário da amostra

| Variável | Descrição |
|----------|-----------|
| `P0620` | Município de moradia da pessoa há 5 anos, código |

---

## Detalhamento das variáveis

### 📊 Fluxos migratórios (principal)

**ID da variável:** `cem_censo_2022_amostra_fluxo_migracao`\
**Unidade de medida:** pessoas

**Cálculo:** $F_{o,d} = \sum_{i \in U} w_i\,\mathbf{1}(\mathrm{P0620}_i = o)\,\mathbf{1}(\mathrm{P0080}_i = d)$

O indicador mostra quantas pessoas moravam no município de origem 5 anos antes do Censo (`P0620`) e moram hoje no município de destino (`P0080`), entre as que mudaram de município (`P0620` diferente de `P0080`). É estimado por área de ponderação de destino e somado por par de municípios, segundo a amostra do Censo Demográfico 2022 do IBGE.

**Exemplo**:
> Em 2022, 23.424 pessoas que moravam em São Paulo (SP) 5 anos antes viviam em Guarulhos (SP).


---

## Detalhamento metodológico

-   **Migrante de data fixa:** morava em UF diferente da atual 5 anos antes (`P0610` ≠ `P0020`, público) — ou em município diferente (`P0620` ≠ `P0080`, controlado).
-   **Já residiu fora do município:** nasceu em outro município ou país (`P0480` = 2 ou 3) **ou** já morou em outro município ou país embora tenha nascido no atual (`P0530 = 1`) — migração ao longo da vida, não só nos últimos 5 anos. É o universo da Tabela 6.1; a soma nacional bate com a Tabela (89,8 milhões de pessoas).
-   **Fluxos migratórios** (só com o controlado): do município de moradia 5 anos antes (`P0620`) para o município atual (`P0080`), só de quem mudou de município (`P0620` diferente de `P0080`). Ficam de fora os códigos `8888888` e `9999999`, que não identificam um município do Brasil. Na GeoReDUS, os fluxos são somados por par de municípios; cada município é um ponto no seu centro populacional, e os pontos se agrupam por UF e regiões do IBGE ao afastar o mapa.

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

- [Migração | amo07](https://gilandrade.github.io/cn22-amo/r/cn22_amo07_migracao.html)
- [Censo 2022 - Microdados da Amostra (repositório de processamento)](https://gilandrade.github.io/cn22-amo/)
- [Microdados e áreas de ponderação do Censo 2022 (IBGE)](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Microdados_e_Areas_de_Ponderacao/)
