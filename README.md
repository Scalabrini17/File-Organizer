# File Organizer

Um script simples em Python para organizar arquivos automaticamente em pastas separadas de acordo com suas extensões.

Este projeto foi desenvolvido como um exercício prático para aprimorar conhecimentos em scripts Python, manipulação de arquivos e uso das bibliotecas padrão `os`, `pathlib` e `shutil`.

## Funcionalidades

- Cria pastas para diferentes tipos de arquivo.

- Identifica a extensão dos arquivos encontrados.

- Move automaticamente os arquivos para a pasta correspondente.

- Disponibiliza um script auxiliar que cria arquivos vazios para testar a organização.

- Funciona sem a instalação de dependências externas.

## Scripts disponíveis

### `Organizador_de_arquivos.py`

É o script principal do projeto. Ao ser executado, ele:

1. Identifica a pasta onde o próprio script está localizado.

1. Cria as subpastas de organização, caso elas ainda não existam.

1. Verifica os arquivos existentes nessa pasta.

1. Move os arquivos com extensões reconhecidas para suas respectivas subpastas.

### `Criador_Organizador_de_arquivos.py`

É um script de demonstração e testes. Ele cria a pasta `arquivos_para_organizar`, gera 35 arquivos vazios com extensões aleatórias e, em seguida, organiza esses arquivos nas subpastas correspondentes.

Os arquivos gerados são apenas arquivos vazios usados para testar o funcionamento do organizador. O script não cria documentos, músicas ou vídeos reais.

## Extensões suportadas

Atualmente, o projeto organiza as seguintes extensões:

- `.txt` → `pasta_txt`

- `.pdf` → `pasta_pdf`

- `.jpeg` → `pasta_jpeg`

- `.png` → `pasta_png`

- `.docx` → `pasta_docx`

- `.csv` → `pasta_csv`

- `.mp3` → `pasta_mp3`

- `.mp4` → `pasta_mp4`

Arquivos com outras extensões não são movidos pelo script.

## Requisitos

- Python 3.12 ou superior.

- Nenhuma biblioteca externa. O projeto utiliza apenas módulos que já fazem parte da biblioteca padrão do Python.

## Como usar

### 1. Clone o repositório

```bash
git clone https://github.com/Scalabrini17/File-Organizer.git
cd File-Organizer
```

### 2. Execute o organizador

```bash
python Organizador_de_arquivos.py
```

O script criará as pastas de destino dentro do diretório do projeto e moverá para elas os arquivos compatíveis encontrados no mesmo local.

### 3. Execute o script de demonstração

Para criar arquivos de teste e organizá-los automaticamente, execute:

```bash
python Criador_Organizador_de_arquivos.py
```

Os arquivos de teste serão criados dentro da pasta `arquivos_para_organizar`.

## Estrutura gerada

Depois da execução, a estrutura poderá ficar semelhante a esta:

```
File-Organizer/
├── Criador_Organizador_de_arquivos.py
├── Organizador_de_arquivos.py
├── pasta_txt/
├── pasta_pdf/
├── pasta_jpeg/
├── pasta_png/
├── pasta_docx/
├── pasta_csv/
├── pasta_mp3/
└── pasta_mp4/
```

Ao executar o script criador, as pastas de organização ficam dentro de `arquivos_para_organizar/`.

## Atenção

O organizador move os arquivos automaticamente. Por isso, recomenda-se executar o script em uma pasta de teste ou conferir os arquivos do diretório antes da execução.

O script considera a extensão do arquivo sem diferenciar letras maiúsculas de minúsculas. Arquivos sem uma das extensões suportadas permanecem no local original.

## Objetivo do projeto

Este projeto faz parte do processo de aprendizado e prática com Python, especialmente nos seguintes temas:

- Automação de tarefas repetitivas.

- Navegação e manipulação de diretórios.

- Criação de pastas e arquivos.

- Uso de caminhos com `pathlib`.

- Movimentação de arquivos com `shutil`.

- Geração de dados de teste.

## Próximos passos

Uma evolução planejada para este projeto é criar uma versão equivalente em **PowerShell (****`.ps1`****)**, permitindo que o organizador seja executado de forma nativa em ambientes Windows.

Outras melhorias que podem ser adicionadas futuramente incluem:

- Permitir que o usuário escolha a pasta a ser organizada.

- Adicionar suporte a mais extensões.

- Evitar conflitos quando já existir um arquivo com o mesmo nome na pasta de destino.

- Criar uma opção para simular a organização antes de mover os arquivos.

- Adicionar argumentos de linha de comando.

- Melhorar as mensagens exibidas durante a execução.

## Status

Projeto inicial em Python, desenvolvido para fins de aprendizado e aprimoramento de conhecimentos em automação de arquivos.

<!-- ## Licença

Nenhuma licença foi definida para este projeto até o momento. -->
