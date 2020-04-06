Após a instalação ser concluída, a pasta `<install-path>/gta-ids/scripts` contém o script responsável pela execução da ferramenta, assim como seu arquivo de configuração. `<install-path>` se refere ao local de instalalação da ferramenta; por padrão, este local é `/root`.

# Configurando a ferramenta

Para configurar a ferramenta, deve-se fazer alterações no arquivo `config-file.conf`. Ele pode ser acessado por um editor de texto com o comando abaixo:

```
nano ~/gta-ids/scripts/config-file.conf
```

O arquivo possui 4 possíveis variáveis que podem ser alteradas:

1. algorithm: Esta variável determina qual algoritmo será utilizado na obtenção de modelos de classificação. Os valores disponíveis são `DecisionTree, LogisticRegression, NeuralNetwork, RandomForest, SupportVectorMachine, MeanVariance`. Cada algoritmo apresenta resultados diferentes quanto a acurácia na detecção, no tempo necessário para o modelo ser obtido, assim como em sua taxa de classificação de fluxos.

2. datasetSize: Esta variável determina qual seção do dataset será utilizada no treinamento do modelo. Seções maiores usualmente oferecem maior acurácia, porém apresentam maior risco de sofrerem sobre ajuste. Além disso, o tempo para obtenção do modelo sofre grande impacto dependendo do tamanho do dataset utilizado. As seções disponíveis são: `2K, 10K, 50K, 100K, 500K, 1M`.

3. iface: Determina o nome da interface de rede a ser monitorada. Este valor deve ser ajustado de acordo com a rede do usuário.

4. toolPath: Determina o local onde a ferramenta está instalada. O valor padrão é `/root/gta-ids`, e somente deve ser alterado caso o usuário opte por instalar a ferramenta em outro diretório.

5. clusterSlaves: Determina os nós escravos do ambiente onde a ferramenta está instalada. Deve possuir o formato "slave01,slave02,...,slave0X" caso executando em um aglomerado, ou "local" caso executando em uma única máquina.

# Executando a ferramenta

Após concluídas as mudanças no arquivo de configuração, acesse como root o diretório `~/gta-ids/scripts/`. Caso seja a primeira execução, use o comando abaixo para dar permissão de execução ao script.

```
chmod +x rt-tapfp
```

Dada a permissão, o comando abaixo pode ser utilizado para executar ferramenta:

```
./rt-tapfp
```