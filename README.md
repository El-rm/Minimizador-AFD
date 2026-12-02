## Como executar

Este projeto está estruturado em um notebook interativo (`.ipynb`) focado na minimização de Autômatos Finitos Determinísticos (AFDs). Você pode executá-lo diretamente na nuvem pelo **Google Colab** ou localmente na sua máquina.

### Opção 1: Google Colab (Recomendado — sem instalação local)

1. Acesse o repositório no GitHub e abra o arquivo `.ipynb` desejado.
2. Clique no botão **Open in Colab** (ou **Abrir no Colab**) no topo da visualização do notebook, ou acesse [colab.research.google.com](https://colab.research.google.com/) e vá em **Arquivo > Fazer upload de notebook** (ou na aba **GitHub**, cole a URL deste repositório).
3. Caso o notebook utilize arquivos de entrada (como definição do AFD em JSON/TXT/CSV), faça o upload deles no painel lateral **Arquivos** (ícone de pasta à esquerda) ou conecte seu Google Drive se o código fizer referência a ele.
4. Execute as células em ordem usando `Shift + Enter` ou clicando em **Ambiente de execução > Executar tudo**.

### Opção 2: Execução local (VS Code ou Jupyter)

Se preferir rodar localmente:

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/SEU_USUARIO/Minimizador-AFD.git](https://github.com/SEU_USUARIO/Minimizador-AFD.git)
   cd Minimizador-AFD
   ```

2. **Crie e ative um ambiente virtual (opcional, mas recomendado):**
   ```bash
   python -m venv .venv
   # Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   # Linux / macOS:
   source .venv/bin/activate
   ```

3. **Instale as dependências:**
   ```bash
   pip install jupyter ipykernel
   # Se houver um arquivo de requisitos no repositório:
   pip install -r requirements.txt
   ```

4. **Abra e execute o notebook:**
   * **VS Code:** abra a pasta no VS Code, clique no arquivo `.ipynb`, selecione o interpretador Python/kernel no canto superior direito e execute as células.
   * **Jupyter Notebook / Lab:** execute `jupyter notebook` (ou `jupyter lab`) no terminal e abra o arquivo `.ipynb` no navegador.

## Saídas geradas

Ao executar o notebook, o processo de minimização produz os resultados configurados no código, como:
* Autômato minimizado e identificação de estados mortos ou inacessíveis;
* Novos estados/classes de equivalência gerados durante a partição;
* Arquivo de saída contendo o AFD minimizado (quando habilitado no notebook).
