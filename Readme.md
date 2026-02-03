
# 📊 Dashboard de Análise de Salários na Área de Dados

🎲 Este projeto consiste em um **dashboard interativo desenvolvido com Streamlit**, focado na análise de salários na área de Dados ao longo dos últimos anos.  
O objetivo é permitir uma **exploração dinâmica dos dados**, utilizando filtros e visualizações gráficas para apoiar análises e tomada de decisão.

---

## 🚀 Funcionalidades

✔️ Filtros interativos por:
- 📅 Ano  
- 🧑‍💼 Senioridade  
- 📄 Tipo de contrato  
- 🏢 Tamanho da empresa  

✔️ Métricas principais (KPIs):
- 💰 Salário médio anual (USD)
- 🏆 Salário máximo
- 📊 Total de registros
- 🧠 Cargo mais frequente

✔️ Visualizações gráficas:
- 📈 Top 10 cargos com maior salário médio
- 📊 Distribuição dos salários anuais
- 🥧 Proporção de tipos de trabalho (remoto / híbrido / presencial)
- 🌍 Mapa mundial com salário médio de **Data Scientists por país**

✔️ 📋 Tabela com dados detalhados filtráveis

---

## 🖼️ Preview do Dashboard

![Dashboard](img/print.jpg)


![Dashboard](img/print2.jpg)
---

## 🛠️ Tecnologias Utilizadas

- 🐍 **Python 3**
- 🎛️ **Streamlit** – criação da interface web interativa
- 📊 **Plotly Express** – gráficos interativos
- 🐼 **Pandas** – manipulação e análise de dados

---

## 📁 Estrutura do Projeto
```bash
📦 dashboard-salarios-dados
├── 📂 data
│ └── df_limpo.csv
├── 📂 img
│ └── print.jpg
├── 📄 app.py
├── 📄 requirements.txt
└── 📄 README.md
```

---

## ⚙️ Como Executar o Projeto Localmente


```bash
1️⃣ Criar o ambiente virtual (VENV)
python3 -m venv .venv

2️⃣ Ativar o ambiente virtual
Windows

.venv\Scripts\Activate
Linux / Mac

source .venv/bin/activate

3️⃣ Atualizar o pip
python.exe -m pip install --upgrade pip

4️⃣ Instalar as dependências
👉 Usando o arquivo requirements.txt:

pip install -r requirements.txt
👉 Ou instalando manualmente:

pip install streamlit
pip install pandas
pip install plotly

5️⃣ Executar a aplicação
streamlit run app.py
Após isso, o navegador abrirá automaticamente o dashboard 🎉
```

## 📌 Fonte dos Dados
Os dados utilizados representam informações salariais da área de Dados, previamente tratados e armazenados no arquivo:

data/df_limpo.csv
Incluem informações como:

- Cargo
- Salário anual em USD
- Ano
- Senioridade
- Tipo de contrato
- Trabalho remoto
- País de residência

## 🎯 Objetivo do Projeto
Este projeto foi desenvolvido com fins educacionais e de portfólio, demonstrando habilidades em:

- Análise de dados
- Visualização interativa
- Desenvolvimento de dashboards
- Python aplicado a Data Science

## ✨ Autor
- 👤 Autor: Rafael Florentino
- 📚 Estudante e entusiasta de Dados e Desenvolvimento de Software

## 📜 Licença
Este projeto é de uso livre para fins educacionais e acadêmicos.



