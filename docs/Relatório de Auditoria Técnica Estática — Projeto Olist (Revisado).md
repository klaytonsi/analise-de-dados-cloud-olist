# Relatório de Auditoria Técnica Estática — Projeto Olist (Revisado)

**Data do relatório original:** 30/12/2026  
**Data da revisão documental:** 31/12/2026  
**Repositório:** https://github.com/klaytonsi/analise-de-dados-cloud-olist  
**Escopo:** oito notebooks da pasta `notebooks/`  
**Branch auditada:** *Não registrada* (o documento original menciona apenas "branch padrão consultada durante a auditoria", sem especificar o nome da branch).  
**SHA do commit auditado:** *Não registrado*.  
**Método:** leitura estática integral do JSON, células, código-fonte, metadados e saídas armazenadas. **Nenhum notebook foi executado, testado ou corrigido nesta auditoria ou nesta revisão; nenhum arquivo de notebook foi alterado.**

---

## 1. Resultado Executivo

- **8/8 notebooks acessíveis** e interpretados como JSON válido.
- **0 erros de saída armazenados do tipo `error`** identificados na inspeção inicial. Isso **não** comprova que todas as células executem hoje.
- Os oito arquivos foram examinados célula por célula no relatório original.
- Foram encontrados pontos positivos relevantes de validação, preservação de fontes, rastreabilidade e análise espacial.
- Existem defeitos, riscos operacionais e limitações que merecem tratamento antes de apresentar o conjunto como um fluxo integralmente reproduzível e seguro.
- **Nenhuma correção foi aplicada aos notebooks.**

### Parecer Geral

**Aprovação condicionada para portfólio, não aprovação técnica irrestrita.** Os notebooks demonstram trabalho investigativo real e boas práticas em várias etapas. Entretanto, há riscos de reprodutibilidade, uso de memória, seleção de fontes, sobrescrita de checkpoint e consistência documental. Os notebooks **04** e **05** apresentam controles técnicos mais maduros; o notebook **07** concentra riscos operacionais importantes.

---

## 2. Identificação dos Arquivos e Governança de Versão

| Notebook | Arquivo | Células | Hash Git do Blob (SHA-1) |
| :--- | :--- | :---: | :--- |
| 01 | `01_Eda.ipynb` | 1 | `fbcb60208877728cc9d189aef32510f53bb8856e` |
| 02 | `02_investigacao_geolocation_olist.ipynb` | 11 | `f29d452f7a8660f71f2cbb2260f5867f02abcfa1` |
| 03 | `03_teste_controlado_cruzamento_espacial_olist_ibge_2025.ipynb` | 15 | `fc883014b84b3b3e058fafb1954c2fb5cd92c6ac` |
| 04 | `04_investigacao_dirigida_geometrias_especiais_AUDITORIA_FINAL_DOWNLOAD_AUTOMATICO.ipynb` | 20 | `b0a35651be74fbe1f9ea262b5e855595172cf582` |
| 05 | `05_piloto_cruzamento_olist_ibge_2025_VERSAO_FINAL.ipynb` | 20 | `4c8b84d0df69ba6a54b66978097389b5281623f4` |
| 06 | `6_Auditoria_Espacial_Olist_IBGE_2025_CORRIGIDO.ipynb` | 25 | `1bb4c2e5bc9a106c75c7a9400469bec15a16f820` |
| 07 | `07_Auditoria_Artefatos_Olist.ipynb` | 7 | `ef976dd28373be30016b66457397947055dc0f33` |
| 08 | `08_Investigacao_Linhagem_source_row_id_22262.ipynb` | 18 | `c4bd4d6f05838c85e5fb53888bb4658495746bd4` |

### Diferença entre Hash de Blob e SHA de Commit (e Registro de Lacunas)

Para fins de rastreabilidade técnica no Git, é fundamental distinguir três identificadores diferentes:

1. **Hash de blob Git (`SHA-1` do objeto):** identifica o conteúdo exato de um **único arquivo** individual armazenado no Git (com o cabeçalho interno `blob <tamanho>\0`). Os oito hashes listados na tabela acima são **hashes de blob**, e **não** representam o estado global do repositório.
2. **SHA de commit:** identifica um **instantâneo completo (snapshot)** de todo o repositório em um determinado momento, incluindo a árvore de arquivos, metadados de autoria, mensagem e ponteiro para o commit pai.
3. **SHA-256 do conteúdo:** hash criptográfico calculado diretamente sobre os bytes puros do arquivo no sistema de arquivos, sem o cabeçalho interno do Git.

> **Nota de rastreabilidade:** o **SHA do commit** e o **nome exato da branch auditada não foram registrados** no relatório original. Os hashes acima permitem identificar individualmente cada arquivo analisado, mas **não** garantem sozinhos a reconstituição do estado global do repositório na data da auditoria.

---

## 3. Taxonomia de Classificação e Defeitos vs. Preferências Técnicas

Para evitar que riscos potenciais ou sugestões de estilo sejam tratados como erros confirmados, esta revisão adota seis classificações padronizadas:

| Classificação | Definição |
| :--- | :--- |
| **Erro confirmado** | Defeito lógico, funcional ou de contrato de dados diretamente observável no código e/ou nas saídas armazenadas. |
| **Risco potencial** | Condição que pode causar falha, corrupção, sobrescrita, inconsistência ou indisponibilidade em determinados cenários de entrada ou execução. |
| **Limitação conhecida** | Restrição metodológica, de escopo, de infraestrutura ou de representação geométrica/estatística que não configura erro de implementação, mas exige ressalva interpretativa. |
| **Melhoria recomendada** | Prática de engenharia, portabilidade, observabilidade ou governança que eleva a robustez e manutenção, sem representar erro imediato. |
| **Não aplicável** | Critério que não se aplica ao contexto do item avaliado. |
| **Não verificado** | Aspecto que não pôde ser confirmado por leitura estática (ex.: execução limpa em ambiente atual). |

### Separação entre Defeitos Reais e Preferências Técnicas

- **Defeitos reais e riscos operacionais prioritários:** itens que comprometem integridade de artefatos, leitura da versão correta de dados ou execução correta de estatísticas (ex.: `P01`, `P14`, `P16`, `P17`, `P11`, `P12`, `P13`, `P15`).
- **Limitações metodológicas e interpretativas:** itens em que a técnica empregada é válida como triagem ou aproximação, mas exige documentação precisa para evitar conclusões indevidas (ex.: `P03`, `P08`, `P19`).
- **Preferências técnicas e melhorias de engenharia:** escolhas de organização ou ergonomia (como dividir a célula monolítica de 506 linhas no Notebook 01, remover células diagnósticas redundantes no Notebook 03 ou alterar convenções de timestamp antes de `.gz` no Notebook 06) **não** são tratadas como defeitos reais, salvo quando induzem risco concreto de erro operacional.

---

## 4. Matriz de Triagem Consolidada (P01–P20)

Todos os 20 achados originais (`P01` a `P20`) foram preservados integralmente abaixo. **Status de todos os itens:** `Pendente` (nenhum notebook foi corrigido ou executado).

| ID | Classificação | Notebook e Célula | Evidência (Origem no Código/Saída) | Impacto | Gravidade | Correção Recomendada | Justificativa | Status |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| **P01** | Risco potencial | `01` / Célula 1 | A extração grava cada membro do ZIP pelo nome-base (`basename`), sem validar colisões de nomes internos. | Dois membros internos com o mesmo nome-base podem sobrescrever silenciosamente o CSV anterior. | **Alta** | Validar unicidade de nomes-base antes de extrair e abortar em caso de colisão. | Garante integridade dos arquivos extraídos sem depender da estrutura interna do ZIP. | Pendente |
| **P02** | Risco potencial | `01` / Célula 1 | ZIP lido integralmente em memória via `read_bytes()` para calcular SHA-256; CSVs extraídos por leitura integral e todas as tabelas mantidas simultaneamente em memória (incluindo `geolocation` com >1 milhão de linhas). | Consumo elevado de RAM e risco de encerramento de sessão (*Out Of Memory*) em ambientes restritos. | **Média** | Calcular SHA-256 em blocos (*chunks*), extrair via streaming e liberar tabelas não utilizadas. | Reduz pico de memória mantendo a mesma validação criptográfica. | Pendente |
| **P03** | Limitação conhecida | `01` / Célula 1 | Análises de vendas e estado não filtram explicitamente status de pedido; utiliza soma de `price` (valor dos itens). | Risco de interpretação equivocada caso `price` seja lido como faturamento reconhecido. | **Média** | Qualificar explicitamente a métrica no texto/saída ou adicionar recorte por `order_status`. | Separa valor bruto de itens de faturamento contábil/operacional. | Pendente |
| **P04** | Melhoria recomendada | `01` / Célula 1 | Uso de `warnings.filterwarnings("ignore")` em escopo global. | Pode ocultar avisos úteis de depreciação, coerção ou comportamento inesperado das bibliotecas. | **Média** | Remover supressão global ou filtrar apenas avisos específicos e conhecidos. | Preserva observabilidade durante diagnóstico e atualização de dependências. | Pendente |
| **P05** | Risco potencial | `02` / Célula 3 | Não exige exatamente um arquivo enviado no upload; em ZIP com múltiplos membros compatíveis seleciona o primeiro; não executa `testzip()` nem verifica CRC integral. | Seleção silenciosa de arquivo incorreto ou leitura de ZIP corrompido. | **Média** | Exigir seleção inequívoca (exatamente 1 arquivo/membro) e executar verificação de CRC antes da leitura. | Evita processar fonte errada ou truncada. | Pendente |
| **P06** | Risco potencial | `02` / Célula 5 | Asserções rígidas para contagens esperadas sem registrar hash ou versão da fonte. | Quebra ou falsa validação se a versão da base Olist mudar sem registro de origem. | **Média** | Registrar SHA-256/versão da fonte antes de aplicar asserções rígidas de contagem. | Vincula expectativas numéricas à identidade comprovada do arquivo. | Pendente |
| **P07** | Risco potencial | `02` / Célula 7 | Uso de `groupby.apply(..., include_groups=False)`, API exigida a partir do Pandas 2.2+, sem fixação explícita de versão. | Falha de execução (`TypeError`) em ambientes com Pandas anterior à versão 2.2. | **Média** | Fixar/verificar versão mínima do Pandas (`>=2.2`) ou registrar *lockfile* de dependências. | Assegura compatibilidade reprodutível entre ambientes. | Pendente |
| **P08** | Limitação conhecida | `02` / Célula 11 | Variável `fora_area_brasil` sinaliza coordenadas fora de um retângulo envolvente de limites. | O nome da variável pode sugerir pertencimento territorial comprovado, quando é apenas triagem retangular. | **Média** | Renomear ou documentar explicitamente como triagem por *bounding box*, não ponto-em-polígono. | Evita conclusões territoriais indevidas a partir de envelope retangular. | Pendente |
| **P09** | Risco potencial | `03` / Célula 2 | Caminhos absolutos específicos da estrutura de datasets anexados no Kaggle. | Pode não existir ou falhar em outra conta, kernel ou ambiente local/Colab. | **Alta** | Parametrizar caminhos via variáveis de configuração/ambiente com validação clara de ausência. | Aumenta portabilidade sem alterar a lógica do teste controlado. | Pendente |
| **P10** | Melhoria recomendada | `03` / Célula 14 | Lê arquivos exportados e apenas exibe ausências/duplicidades para inspeção visual, sem asserção bloqueante. | Falhas de exportação, contagem incorreta ou duplicidade podem passar despercebidas. | **Média** | Converter a inspeção visual em asserções bloqueantes para existência, contagem e unicidade. | Impede avanço silencioso com artefatos inválidos. | Pendente |
| **P11** | Risco potencial | `05` / Célula 6 | Validação de caminhos com `Path` em Linux pode não reconhecer separadores invertidos (`\`) em nomes ZIP; extração não define limite explícito de tamanho descompactado. | Proteção contra *Zip Slip* não universal e exposição teórica a expansão excessiva de disco. | **Média** | Normalizar separadores (`\` -> `/`) na validação de nomes internos e impor limite máximo de tamanho extraído. | Fecha lacunas de segurança defensiva na extração de arquivos. | Pendente |
| **P12** | Risco potencial | `05` / Célula 8 | No modo de contingência com 27 ZIPs estaduais, não confere explicitamente o CRS de cada parte antes de concatenar. | Risco de misturar sistemas de referência espacial distintos caso alguma parte estadual divirja. | **Média** | Validar igualdade de CRS em cada shapefile estadual antes da concatenação. | Preserva consistência geométrica no modo de contingência. | Pendente |
| **P13** | Risco potencial | `05` / Células 8 e 12 | Saída armazenada registra RSS aproximado de `1.003 MB` (~1 GB) já no piloto de 50.000 registros. | Escalar diretamente para 1.000.163 registros pode esgotar a memória disponível do ambiente. | **Alta** | Definir plano de processamento em blocos, checkpoint e persistência particionada antes de escalar. | O piloto não valida capacidade para execução integral em memória. | Pendente |
| **P14** | Erro confirmado | `06` / Célula 23 | Lê `divergencias_uf.csv` por caminho fixo, sem usar o caminho efetivo (potencialmente com timestamp) produzido na célula 22. | Quando a célula 22 gera arquivo com timestamp por já existir o nome-base, a célula 23 pode ler versão antiga e desatualizada. | **Alta** | Reutilizar diretamente a variável com o caminho efetivo gravado na célula 22. | Elimina risco concreto de inconsistência entre exportação e releitura. | Pendente |
| **P15** | Risco potencial | `07` / Células 2–3 | Na célula 2, a extração não repete validação de caminhos seguros na própria célula; na célula 3, seleciona o primeiro ZIP encontrado sem garantir unicidade. | Extração dependente de validação externa à célula e risco de auditar ZIP ambíguo. | **Média** | Validar caminhos seguros dentro da célula 2 e exigir unicidade na seleção do ZIP na célula 3. | Garante autonomia segura e seleção inequívoca da fonte auditada. | Pendente |
| **P16** | Erro confirmado | `07` / Célula 3 | Lista de nomes candidatos não reconhece `geolocation_lat` e `geolocation_lng`. | Nas saídas armazenadas, o notebook não calcula extensão geográfica nem estatísticas por município. | **Média** | Incluir `geolocation_lat` e `geolocation_lng` no mapeamento de colunas candidatas. | Corrige omissão confirmada que impediu o cálculo das métricas esperadas. | Pendente |
| **P17** | Risco potencial | `07` / Célula 6 | Grava `classificacao_50000.csv.gz` diretamente no Drive sobrescrevendo o checkpoint de mesmo nome sem backup, hash anterior, confirmação ou versionamento. | Risco operacional concreto de perda irreversível do checkpoint anterior. | **Alta** | Gravar com nome versionado/timestamp, exigir confirmação ou realizar backup com hash antes de substituir. | Protege o artefato principal de referência contra sobrescrita acidental. | Pendente |
| **P18** | Risco potencial | `08` / Célula 9 | Se houver mais de um CSV (ou múltiplos membros no ZIP), escolhe o primeiro sem exigir seleção inequívoca. | Risco de comparar o checkpoint contra cópia incorreta ou desatualizada da fonte. | **Média** | Exigir exatamente um CSV/membro compatível ou interromper em caso de ambiguidade. | Garante rastreabilidade confiável da fonte original comparada. | Pendente |
| **P19** | Limitação conhecida | `08` / Célula 11 | Função descrita como "correspondência exata" normaliza texto e arredonda números a 10 casas decimais. | A equivalência verificada é após normalização, não igualdade estrita *byte a byte*. | **Média** | Documentar explicitamente a regra como "correspondência após normalização e arredondamento (10 casas)". | Alinha a nomenclatura técnica ao comportamento real do algoritmo. | Pendente |
| **P20** | Limitação conhecida | `08` / Célula 15 | A UF espacial `SP` é codificada como texto fixo no código, não recalculada nem lida de um artefato nesta célula. | A comparação depende de referência externa fixa em código; se o artefato mudar, o texto não se atualiza. | **Média** | Ler a UF espacial diretamente do artefato auditado ou documentar explicitamente como constante de referência histórica. | Melhora rastreabilidade da evidência espacial citada. | Pendente |

---

## 5. Auditoria Célula por Célula (Síntese Técnica Preservada)

### Notebook 01 — EDA (`01_Eda.ipynb`)
- **Estrutura:** célula única com ~506 linhas (dificulta execução parcial, diagnóstico e manutenção — melhoria de organização, não erro funcional).
- **Célula 1:** importa bibliotecas, configura diretórios, recebe ZIP, verifica CRC e nomes, extrai 9 CSVs, calcula hash, carrega tabelas, inspeciona qualidade/chaves/relacionamentos/cronologia/vendas/produtos/clientes/avaliações/pagamentos/logística e exporta CSVs e metadados.
- **Pontos positivos:** inventário das 9 tabelas; ausências e duplicidades; chaves e órfãos; `errors="coerce"` em datas; `validate="many_to_one"`; exportação; hash do ZIP e metadados.
- **Achados associados:** `P01`, `P02`, `P03`, `P04`.
- **Outras observações registradas:** comparações cronológicas com datas ausentes resultam em falso (ausências mostradas separadamente, mas não incorporadas à interpretação das contagens); metadados registram Pandas e NumPy sem versões completas do ambiente/origem/licença; tabela `findings` criada vazia e exportada; upload manual não valida explicitamente envio único antes de selecionar o ZIP.
- **Parecer:** EDA abrangente, porém monolítica e pesada; requer qualificação da métrica de vendas.

### Notebook 02 — Investigação de Geolocalização (`02_investigacao_geolocation_olist.ipynb`)
- **Células 1–2:** documentação de objetivo/entrada/cuidado interpretativo, imports e configuração. Adequadas.
- **Célula 3:** upload CSV/ZIP e seleção de geolocation (`P05`).
- **Célula 4:** validação de colunas e conversão de lat/lng. Positiva; não verifica finitos e limites geográficos nesta etapa.
- **Célula 5:** duplicatas exatas, deduplicação e asserções rígidas (`P06`).
- **Célula 6:** explicação de que variação por CEP não significa erro. Boa documentação.
- **Célula 7:** contagem de pares distintos por CEP com `include_groups=False` (`P07`).
- **Célula 8:** distância aproximada entre extremos do retângulo envolvente (limitação já declarada).
- **Célula 9:** variações de cidade e UF. Boa abordagem exploratória.
- **Célula 10:** exporta três CSVs (não registra hash dos resultados nem cria pasta específica).
- **Célula 11:** filtro por retângulo envolvente com variável `fora_area_brasil` (`P08`).
- **Parecer:** investigação útil e cuidadosa, com ressalva de compatibilidade e interpretação do filtro geográfico.

### Notebook 03 — Teste Controlado Olist × IBGE (`03_teste_controlado_cruzamento_espacial_olist_ibge_2025.ipynb`)
- **Célula 1:** define teste de 5.000 registros determinísticos e regra de não inferir exterioridade. Boa.
- **Célula 2:** imports e caminhos absolutos do Kaggle (`P09`).
- **Células 3–6:** verificação e listagem diagnóstica de arquivos/diretórios (células 4–6 úteis, porém redundantes).
- **Célula 7:** bloqueio quando faltam arquivos auxiliares. Positiva.
- **Célula 8:** lê 3 colunas, valida contagem rígida e ausência de coordenadas. Positiva.
- **Célula 9:** amostra com `random_state=2026`, mantém duplicatas e valida limites numéricos. Nota: `source_row_id` é índice original zero-based, não linha física com cabeçalho.
- **Célula 10:** carrega malha e valida CRS, quantidade, geometria e código (não valida explicitamente unicidade de `CD_MUN`).
- **Célula 11:** cria pontos, executa `within` e `intersects`, classifica interior/fronteira/múltiplas interseções. Boa lógica espacial.
- **Células 12–13:** exportação, critérios de aprovação e limites da amostra. Muito boa documentação.
- **Célula 14:** inspeção visual de exportação sem bloqueio (`P10`).
- **Célula 15:** relê malha e identifica áreas especiais (repete leitura e não valida colunas antes de usar).
- **Estado das saídas:** células de código **não** apresentam saídas armazenadas no arquivo examinado (não prova falha, mas não carrega evidência de execução).
- **Parecer:** bom teste controlado, com caminhos pouco portáveis e validação final insuficientemente bloqueante.

### Notebook 04 — Auditoria de Geometrias Especiais (`04_investigacao_dirigida_geometrias_especiais_AUDITORIA_FINAL_DOWNLOAD_AUTOMATICO.ipynb`)
- **Células 1–2:** objetivo, fontes, critérios, limites e seção de ambiente. Muito boa.
- **Célula 3:** instala GeoPandas apenas se ausente e registra versões (não fixa versões exatas).
- **Células 4–5:** fontes oficiais, validação ZIP, download em blocos, arquivo temporário, retentativas, renomeação atômica e SHA-256. Forte; não fixa versão/data de publicação do dataset Olist.
- **Células 6–7:** valida 5.573 feições, CRS, geometria e quatro códigos-alvo direto do ZIP. Forte.
- **Células 8–9:** separa componentes Polygon, valida 17 componentes, pontos representativos e associação ao polígono-pai. Forte (soma de áreas em graus quadrados usada apenas como identidade geométrica).
- **Células 10–11:** testes sintéticos (ponto externo pode cair em outra feição, limitação reconhecida).
- **Células 12–13:** reprojeta para CRS métrico, contatos lineares, áreas sobrepostas e validação de 27 relações. Forte.
- **Células 14–15:** percorre 1.000.163 registros em blocos, colunas mínimas, linha física e valida 21 correspondências. Forte.
- **Células 16–17:** quatro grupos de coordenadas repetidas, nove linhas e cinco ocorrências excedentes. Forte.
- **Células 18–20:** exporta seis CSVs derivados e ZIP; afirma que execução limpa no Colab ainda é necessária.
- **Parecer:** notebook tecnicamente consistente e bem documentado.

### Notebook 05 — Piloto de 50.000 Registros (`05_piloto_cruzamento_olist_ibge_2025_VERSAO_FINAL.ipynb`)
- **Células 1–3:** piloto, escopo, critérios, listagem Kaggle (pode gerar saída excessiva) e configuração.
- **Célula 4:** instala versões compatíveis (intervalos, não lockfile; aviso de reinício de kernel), cria diretório e helper de hash.
- **Células 5–6:** download IBGE, CRC, contingência estadual e exigência da Olist anexada (`P11`).
- **Células 7–8:** lê malha, valida CRS, 5.573 feições, códigos e geometrias (`P12`).
- **Células 9–10:** amostra de 50.000, ID iniciado em 1, duplicatas mantidas e validação de coordenadas. Forte.
- **Células 11–12:** `sjoin` com `intersects`, interior/fronteira e medição de tempo/memória com RSS ~`1.003 MB` (`P13`).
- **Células 13–16:** agregação, envelope da malha, asserções e JSON de validação. Positiva.
- **Células 17–20:** round-trip Parquet (não compara todos os campos nem hash dos Parquets), decisão de liberação e empacotamento dos três artefatos.
- **Parecer:** um dos notebooks mais maduros do conjunto; processamento integral não validado.

### Notebook 06 — Auditoria Espacial Corrigida (`6_Auditoria_Espacial_Olist_IBGE_2025_CORRIGIDO.ipynb`)
- **Células 1–5:** leitura, preservação, montagem do Drive, busca recursiva (pode ser custosa no Drive) e parada em ambiguidade.
- **Células 6–7:** verifica ZIP, CRC, extensões e SHA-256 (não associa nesta célula cada componente ao mesmo basename).
- **Células 8–9:** leitura direta/WKB e instalação por intervalos (inclui `pyarrow` não utilizado no restante do notebook).
- **Células 10–13:** leitura via `/vsizip/`, validação de CRS/geometrias/WKB/códigos e checkpoint de 50 mil IDs.
- **Células 14–18:** hipótese EPSG:4326, cruzamento, classificação interior/fronteira e comparação de UF declarada com espacial.
- **Células 19–20:** investigação de `ID 22261`, com coincidência de UF na saída armazenada.
- **Células 21–22:** exporta quatro arquivos com nomes alternativos (timestamp antes de `.gz`, convenção irregular mas legível).
- **Célula 23:** lê `divergencias_uf.csv` por caminho fixo (`P14`).
- **Célula 24:** localiza `source_row_id=22262` no checkpoint (não substitui análise da célula 20).
- **Célula 25:** limites e critérios (coerente com 22261).
- **Esclarecimento de linhagem:** não há evidência suficiente para afirmar que `22261` e `22262` sejam o mesmo registro. O notebook 06 investiga `22261` e também consulta `22262`; o notebook 08 aprofunda a linhagem de `22262`.
- **Parecer:** boa auditoria espacial, mas a célula 23 tem risco concreto de ler CSV antigo.

### Notebook 07 — Auditoria de Artefatos (`07_Auditoria_Artefatos_Olist.ipynb`)
- **Célula 1:** inventário completo do ZIP, SHA-256, CRC, nomes duplicados, caminhos inseguros, Parquets e JSON. Mantém Parquets em memória; apenas imprime achados sem interromper ou salvar relatório.
- **Célula 2:** auditoria relacional; não exige unicidade de `source_row_id` na classificação e não repete validação de caminhos seguros na extração (`P15`).
- **Célula 3:** escolhe primeiro ZIP sem unicidade (`P15`) e não reconhece `geolocation_lat`/`geolocation_lng` (`P16`).
- **Célula 4:** identifica DataFrames globais em memória (dependente de execução prévia).
- **Célula 5:** audita coordenadas/estados e encontra linha declarada `RN` com coordenadas em `SP` (sem novo cruzamento espacial).
- **Célula 6:** sobrescrita direta de `classificacao_50000.csv.gz` sem proteção (`P17`).
- **Célula 7:** localiza ZIP IBGE e imprime caminho (sem validar integridade).
- **Parecer:** mistura auditoria, exploração e gravação de checkpoint; a célula 6 exige atenção prioritária.

### Notebook 08 — Investigação de Linhagem `source_row_id=22262` (`08_Investigacao_Linhagem_source_row_id_22262.ipynb`)
- **Células 1–3:** escopo somente leitura e montagem do Drive (imprime existência do CSV de divergências sem lê-lo/validá-lo).
- **Células 4–5:** hash do checkpoint, leitura e seleção única (índice atual `22261`, ID `22262`).
- **Células 6–7:** busca textual em notebooks do Drive (custosa e truncada em 5.000 caracteres por célula).
- **Células 8–9:** procura CSV/ZIP escolhendo o primeiro sem exigir unicidade (`P18`).
- **Células 10–11:** comparação por conteúdo com normalização e arredondamento a 10 casas (`P19`).
- **Células 12–13:** índice Pandas `22261`, posição de dados 1-based `22262`, linha física aproximada `22263`.
- **Células 14–15:** confirma `RN` no registro original; UF espacial `SP` está fixa no código (`P20`).
- **Células 16–18:** verifica hash do checkpoint antes/depois, salva JSON/CSV novos e define critério de encerramento sem corrigir fonte.
- **Parecer:** investigação bem conduzida e cautelosa; preservação do checkpoint confirmada nas saídas armazenadas.

---

## 6. Pontos Positivos a Preservar

1. Uso de hashes e validação de integridade em fontes e checkpoints.
2. Preservação das fontes originais em notebooks investigativos.
3. Amostragem determinística e identificação explícita de linhas.
4. Uso correto de `within` e `intersects` com distinção de fronteira.
5. Separação entre classificação por registro e tabela de relações.
6. Uso de `validate` em merges relacionais.
7. Asserções de integridade e validação de round-trip Parquet.
8. Processamento em blocos no notebook 04.
9. Documentação de limitações e recusa em classificar divergências automaticamente como erro.
10. Exportação de evidências e metadados.

---

## 7. Limitações da Auditoria Estática e Itens Não Verificados

Por se tratar exclusivamente de inspeção estática, os seguintes pontos **não foram comprovados** (`Não verificado`):

- Execução limpa e completa dos oito notebooks na infraestrutura atual.
- Reprodutibilidade após reinício de sessão.
- Disponibilidade futura dos endpoints públicos e dos caminhos Kaggle/Drive.
- Identidade/versionamento formal de todas as fontes e respectivas licenças/termos.
- Capacidade de executar cruzamento espacial integral de 1.000.163 registros.
- Consistência integral entre todas as versões de CSVs, Parquets, checkpoints e relatórios.
- Precisão territorial para todos os registros Olist.
- Estado global do repositório na data da auditoria (SHA do commit e branch auditada não registrados).

As saídas armazenadas nos notebooks constituem **evidências históricas** contidas nos arquivos, não execução independente desta auditoria.

---

## 8. Priorização Recomendada para Correção Futura

1. **Prioridade 1 — Segurança e Integridade (`Alta`):**
   - Proteger o checkpoint no notebook `07` (`P17`).
   - Impedir colisão de nomes-base na extração do notebook `01` (`P01`).
   - Fazer a célula 23 do notebook `06` ler exatamente o arquivo gerado pela célula 22 (`P14`).
2. **Prioridade 2 — Reprodutibilidade e Escala:**
   - Parametrizar caminhos do notebook `03` (`P09`).
   - Planejar memória/blocos antes de escalar o piloto do notebook `05` (`P13`).
   - Fixar versões de dependências (`P07`), validar seleção inequívoca de fontes (`P05`, `P15`, `P18`), reforçar extração (`P11`) e verificar CRS individual no notebook `05` (`P12`).
3. **Prioridade 3 — Clareza Analítica e Correção de Omissão:**
   - Corrigir reconhecimento de `geolocation_lat`/`geolocation_lng` no notebook `07` (`P16`).
   - Qualificar métrica de vendas (`P03`), interpretação do envelope retangular (`P08`), normalização (`P19`) e origem da UF espacial `SP` (`P20`).
   - Tratar supressão global de avisos (`P04`), uso de memória no notebook `01` (`P02`), vínculo de hash às asserções (`P06`) e asserções bloqueantes de exportação (`P10`).

---

## 9. Decisão Final e Pendências

- **Auditoria estática dos oito notebooks:** concluída.
- **Revisão documental do relatório:** concluída (todos os 20 achados `P01`–`P20` preservados e triados).
- **Situação do projeto:** aprovado com ressalvas para apresentação como portfólio investigativo; ainda **não** aprovado como pipeline integral reproduzível e pronto para produção.
- **Pendências:** correção e teste em execução limpa dos itens `P01`–`P20`, além do registro formal do SHA do commit e da branch em futuras auditorias.