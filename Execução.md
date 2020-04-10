Após a instalação ser concluída, a pasta `<install-path>/gta-ids/scripts` contém o script responsável pela execução da ferramenta, assim como seu arquivo de configuração. `<install-path>` se refere ao local de instalalação da ferramenta; por padrão, este local é `/root`.

# Configurando a ferramenta

Para configurar a ferramenta, deve-se fazer alterações no arquivo `config-file.conf`. Ele pode ser acessado por um editor de texto com o comando abaixo:

```
nano ~/gta-ids/scripts/config-file.conf
```

O arquivo possui 7 possíveis variáveis que podem ser alteradas, com 3 dessas sendo parte da configuração básica da ferramenta, 3 para o modo de classificação online e 1 para o modo offline. Estas são, em ordem:

1. toolPath: Determina o local onde a ferramenta está instalada. O valor padrão é `/root/gta-ids`, e somente deve ser alterado caso o usuário opte por instalar a ferramenta em outro diretório.

2. clusterSlaves: Determina os nós escravos do ambiente onde a ferramenta está instalada. Deve possuir o formato "slave01,slave02,...,slave0X" caso executando em um aglomerado, ou "local" caso executando em uma única máquina.

3. datasetSize: Esta variável determina qual seção do dataset será utilizada no treinamento do modelo. Seções maiores usualmente oferecem maior acurácia, porém apresentam maior risco de sofrerem sobre ajuste. Além disso, o tempo para obtenção do modelo sofre grande impacto dependendo do tamanho do dataset utilizado. As seções disponíveis são: `2K, 10K, 50K, 100K, 500K, 1M`.

4. algorithm: Esta variável determina qual algoritmo será utilizado na obtenção de modelos de classificação. Os valores disponíveis são `DecisionTree, LogisticRegression, NeuralNetwork, RandomForest, SupportVectorMachine, MeanVariance`. Cada algoritmo apresenta resultados diferentes quanto a acurácia na detecção, no tempo necessário para o modelo ser obtido, assim como em sua taxa de classificação de fluxos.

5. iface: Determina o nome da interface de rede a ser monitorada. Este valor deve ser ajustado de acordo com a rede do usuário.

6. continuous: Determina se o método de execução Continuous Processing será utilizado. Este método oferece menores latências, auxiliando na capacidade de classificação, porém não possui tolerância de "exatamente um" do modo normal de execução. Esta variável deve permanecer comentada para não ser utilizada.

7. algorithmSelection: Seleciona quais algoritmos serão utilizados no modo de processamento offline. Os algoritmos podem ser executados individualmente, ou pode ser utilizada a palavra-chave "All" para executar todos os algoritmos disponíveis em sequência.

# Executando a ferramenta

Após concluídas as mudanças no arquivo de configuração, acesse como root o diretório `~/gta-ids/scripts/`. Caso seja a primeira execução, use o comando abaixo para dar permissão de execução aos scripts.

```
chmod +x rt-tapfp-offline
chmod +x rt-tapfp-online
```

Dada a permissão, o comando abaixo pode ser utilizado para executar ferramenta. É necessário substituir `<modo_de_execução>` pelo modo de execução desejado, sendo estes `online` ou `offline`.

```
./rt-tapfp-<modo_de_execução>
```