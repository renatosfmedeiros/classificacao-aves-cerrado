# Classificador de Aves do Cerrado

Este projeto utiliza Deep Learning para identificar 14 espécies de aves da família *Psittacidae* encontradas no cerrado brasileiro. Desenvolvido para a disciplina de Deep Learning (Matemática Aplicada) sob orientação do Prof. Vinícius de Carvalho Ríspoli.

## Autores

* Bruno Martins Valério Bomfim
* Renato Santos Fernandes de Medeiros

## Desenvolvimento

O projeto seguiu um pipeline de seis etapas para comparar o desempenho de redes neurais do zero vs. modelos pré-treinados:

1. **Análise e Pré-processamento:** Dataset com 2879 imagens. Redimensionamento padrão para 320x320.
2. **Data Augmentation:** Uso de `RandomHorizontalFlip`, `RandomResizedCrop`, `ColorJitter` e `RandomErasing` para combater o desbalanceamento de classes.
3. **CNN do Zero:** Arquitetura VGG-like com 5 blocos convolucionais.
4. **Transfer Learning:** Uso da **EfficientNetV2-L** (pré-treinada na ImageNet) com extração de características.
5. **Fine-Tuning:** Ajuste fino de todas as camadas do modelo EfficientNet.
6. **Benchmarking:** Avaliação final em conjunto de teste independente.

## Resultados Comparativos

| Abordagem | Acurácia (Validação) | Status |
| --- | --- | --- |
| **CNN do Zero** | 27.78% | Baseline |
| **Transfer Learning** | 75.00% | Classificador treinado |
| **Fine-Tuning** | **92.94%** | Modelo final otimizado |

### Desempenho no Teste Final (Modelo Otimizado)

* **Acurácia Global:** 97.32%
* **F1-Score:** 0.9731
* **Imagens de Teste:** 112 imagens (8 por classe)

## Tecnologias

* **Linguagem:** Python
* **Framework:** PyTorch
* **Modelo Principal:** EfficientNetV2-L
* **Processamento:** Torchvision, WeightedRandomSampler

## Referências

* TAN, M.; LE, Q. V. **EfficientNetV2: Smaller Models and Faster Training**. arXiv, 2021.
* RISPOLI, V. C. **Notas de Aula: Redes Neurais Convolucionais**.
* Documentação Oficial PyTorch (EfficientNetV2-L).
