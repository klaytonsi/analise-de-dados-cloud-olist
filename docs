Investigação de Linhagem — source_row_id = 22262

Projeto: Análise de Dados com Cloud — Olist
Data da investigação: 25/12/2026
Status: Investigação concluída, com limitações documentais registradas.

1. Objetivo

Investigar a origem do identificador "source_row_id = 22262", rastrear o registro até a base original da Olist e verificar se a divergência espacial foi introduzida durante o processamento.

A investigação foi realizada sem modificar os dados originais, o checkpoint ou os resultados da auditoria espacial.

2. Origem do identificador

Foi localizado o código no Notebook 05:

"05_piloto_cruzamento_olist_ibge_2025 (1).ipynb", célula 8.

pilot.insert(0, "source_row_id", np.arange(1, len(pilot) + 1, dtype=np.int64))

A amostra é carregada com:

nrows=PILOT_ROWS

O valor de "PILOT_ROWS" corresponde a 50.000 registros.

Consequentemente:

- Primeiro registro: ID 1.
- Segundo registro: ID 2.
- Registro de índice Pandas 22261: ID 22262.

O identificador é sequencial e criado durante o processamento. Não é um identificador original fornecido pela Olist.

3. Correspondência com a fonte original

A investigação localizou o arquivo:

"olist_geolocation_dataset.csv"

Foram comparados cinco campos:

- "geolocation_zip_code_prefix"
- "geolocation_lat"
- "geolocation_lng"
- "geolocation_city"
- "geolocation_state"

Resultado:

- Registros na fonte original: 1.000.163.
- Correspondências exatas encontradas: 1.
- Índice Pandas encontrado: 22261.
- CEP: 2116.
- Latitude: -23.515978.
- Longitude: -46.582170.
- Cidade: são paulo.
- UF: RN.

A correspondência foi realizada pelo conteúdo dos campos, não apenas pela posição do registro.

4. Diferença entre índice e identificador

O índice Pandas começa em zero.

O identificador "source_row_id" começa em um.

Portanto:

Referência| Valor
Índice Pandas| 22261
source_row_id| 22262
Posição entre os registros de dados| 22262
Linha física aproximada, incluindo cabeçalho| 22263

Essa diferença é esperada e não representa erro de processamento.

5. Comparação com o checkpoint

Arquivo:

"OLIST_CHECKPOINTS/classificacao_50000.csv.gz"

A investigação encontrou exatamente um registro com "source_row_id = 22262".

Resultados:

- Índice Pandas no checkpoint: 22261.
- UF declarada: RN.
- Cidade declarada: são paulo.

O registro apresentou correspondência exata com a fonte original nos cinco campos comparados.

Integridade do checkpoint

Foi calculado o SHA-256 antes e depois da investigação.

Hash:

"96a08b11d791db75503fdfcc0d813ccca79c31104c8a7ddf868486f9b27335f9"

Os valores registrados foram idênticos.

Resultado: a investigação não modificou o checkpoint durante sua execução.

6. Divergência espacial

Arquivo:

"divergencias_uf.csv"

A auditoria espacial do Notebook 07 identificou:

- UF declarada na fonte: RN.
- UF determinada espacialmente: SP.
- Município espacial: São Paulo.
- Código IBGE: 3550308.

A coordenada corresponde geograficamente a São Paulo/SP.

A UF RN já estava presente no registro correspondente da fonte original.

Portanto, não há evidência de que a auditoria espacial tenha introduzido essa divergência.

A investigação demonstra uma inconsistência entre os atributos declarados na fonte e a localização geográfica da coordenada.

7. Limitações documentais

Embora o código de criação do identificador tenha sido localizado no Notebook 05, não foi estabelecida uma cadeia documental inequívoca entre essa versão específica do notebook e a geração do checkpoint "classificacao_50000.csv.gz".

Também não foi realizada nesta etapa uma recalculação independente do SHA-256 do checkpoint.

Assim, a origem sequencial do identificador está demonstrada no código localizado, e sua correspondência com a fonte original e o checkpoint foi confirmada pelos resultados registrados.

Entretanto, a identificação exata da versão produtora do checkpoint permanece uma limitação documental.

8. Conclusão técnica

A investigação permite concluir que:

1. "source_row_id" é um identificador sequencial atribuído durante a preparação do piloto.
2. O valor 22262 corresponde ao índice Pandas 22261.
3. O registro foi localizado uma única vez na fonte original pelos cinco campos comparados.
4. A UF RN já estava presente na fonte original.
5. O checkpoint contém os mesmos atributos do registro original.
6. A auditoria espacial identificou SP para a coordenada analisada.
7. A integridade do checkpoint foi preservada durante a investigação, conforme os hashes registrados.
8. A versão exata do Notebook 05 responsável pela geração do checkpoint ainda não foi comprovada documentalmente.

Conclusão final: a divergência RN × SP não foi introduzida pela auditoria espacial. Ela já existia nos atributos da fonte original. A investigação identificou a origem sequencial do identificador e documentou a linhagem do registro, preservando as limitações de rastreabilidade ainda existentes.

---

Projeto: Análise de Dados com Cloud — Olist
Documento: Investigação de Linhagem do source_row_id 22262
Status: Concluído com ressalva documental.
