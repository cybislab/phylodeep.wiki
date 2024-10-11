## Instalação
A documentação do Anaconda tem instruções específicas para a [instalação](https://docs.anaconda.com/miniconda/miniconda-install/) em Linux, macOS e Windows. Siga-as!

## Inicialização
Concluída a instalação, se você escolheu adicionar Conda ao $PATH (o default da instalação), a próxima instrução é desnecessária, e é apenas necessário reiniciar o terminal. Caso contrário, execute o comando:

`conda activate`

Se a linha de comando contiver (base), a inicialização foi bem-sucedida.

## Criação de um novo ambiente
A ideia da distribuição conda é isolar os pacotes e versões utilizadas em seu próprio ambiente, facilitando a reprodução do setup e o uso de diversas versões de bibliotecas ao mesmo tempo. Não instale pacotes e bibliotecas no ambiente base!

Crie e inicialize um ambiente específico para phylodeep, utilizando Python 3.9:

`conda create --name phyloenv python=3.9
conda activate phyloenv
`

Lembre de iniciar o ambiente antes de instalar pacotes e bibliotecas! Para trocar de ambiente, basta apenas ativar outro. Para desativar o ambiente, use o comando:

`conda deactivate`

Se for necessário remover o ambiente, utilize:

`conda remove --name phyloenv --all`

ou

`conda env remove --name phyloenv`