## Instalação no Octave

O pacote [Symbolic para GNU Octave](https://github.com/cbm755/octsympy) é requisito para essa biblioteca. Você pode utilizar o comando ver('symbolic') para saber a versão instalada. O pacote pode ser instalado utilizando:

`pkg install -forge symbolic`

Para instalar o symdel executar na linha de comando do Octave:

`pkg install https://github.com/tiagosutter/symdel/archive/v1.2.0.tar.gz`

Lembrando que no Octave é necessário carregar os pacotes que serão utilizado, para carregar a biblioteca use

`pkg load symdel`

* O pacote Symbolic para Octave depende do Python e do Sympy instalados. Para mais informações veja as instruções para o seu sistema operacional no repositório do [pacote Symbolic para GNU Octave](https://github.com/cbm755/octsympy).
 Para Windows existe uma opção que já vem com o Python e o Sympy (mas nada impede de baixar Python e instalar o Sympy).

## Instalação no MATLAB
Symbolic Toolbox é requisito utilizar essa biblioteca. Você pode usar o comando `ver('symbolic')` para saber a versão dessa toolbox instalada. Pode ver uma lista das toolbox instaladas utilizando o comando `ver`

Atualmente a forma mais conveniente de fazer a instalação é através [do arquivo symdel.mltbx](https://github.com/tiagosutter/symdel/releases/tag/v1.1.0).

Após baixar o arquivo pode-se arrastar `symdel.mltbx` para a linha de comando do MATLAB, soltar e depois clicar em _Install_, ou então navegar para a basta onde o arquivo foi baixado através do MATLAB, e dar duplo clique no arquivo `symdel.mltbx`, e depois clicar em _Install_. \*

Existem ainda outras opções, como usar o comando `uiopen([caminho])`, passando como parâmetro o caminho para o arquivo `symdel.mltbx`

## Posso ver o que tem dentro do arquivo .mltbx para MATLAB?
Sim, o arquivo .mltbx não é nada além de um .zip com arquivos de código e de informação, então basta descompactar para ver os arquivos, ou então renomear de `symdel.mltbx` para `symdel.zip` \** e abrir.

***

\* Alguns sistemas podem já estar configurados para abrir o .mltbx com o MATLAB, de forma que basta dar um duplo clique no arquivo para realizar a instalação, mesmo estando fora do programa.

\** Ao renomear para .zip o MATLAB deixará de reconhecer o arquivo como um instalador de Toolbox, mas basta renomear de volta para symdel.mltbx para que volte a funcionar. Vale destacar que a alteração de arquivos dentro do .mltbx pode comprometer a instalação.