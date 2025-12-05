# 📊 Análise de Dados de Chicago com SQL e Python

<p align="center">
  <img src="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DB0201EN-SkillsNetwork/labs/FinalModule_Coursera_V5/images/SN_web_lightmode.png" width="300" alt="IBM Skills Network">
</p>

## 📋 Descrição

Este projeto é parte do curso **IBM Data Science Professional Certificate** e demonstra habilidades em análise de dados usando **SQL** e **Python**. O projeto analisa três conjuntos de dados públicos da cidade de Chicago para extrair insights sobre indicadores socioeconômicos, escolas públicas e crimes.

## 🎯 Objetivos

- Carregar e manipular conjuntos de dados CSV usando Pandas
- Criar e gerenciar um banco de dados SQLite
- Executar consultas SQL para responder perguntas analíticas
- Praticar subconsultas, agregações e junções em SQL

## 📁 Conjuntos de Dados

O projeto utiliza três conjuntos de dados do Portal de Dados de Chicago:

| Dataset | Descrição |
|---------|-----------|
| **Census Data** | Indicadores socioeconômicos por área comunitária (2008-2012) |
| **Public Schools** | Dados de desempenho das escolas públicas (2011-2012) |
| **Crime Data** | Incidentes de crimes reportados em Chicago |

## 🛠️ Tecnologias Utilizadas

- **Python 3.x**
- **Pandas** - Manipulação de dados
- **SQLite3** - Banco de dados
- **SQL Magic** - Execução de SQL no Jupyter
- **Jupyter Notebook** - Ambiente de desenvolvimento

## 📝 Problemas Resolvidos

O notebook resolve 10 problemas analíticos, incluindo:

1. ✅ Total de crimes registrados
2. ✅ Áreas com renda per capita baixa
3. ✅ Crimes envolvendo menores
4. ✅ Sequestros de crianças
5. ✅ Tipos de crimes em escolas
6. ✅ Média de segurança por tipo de escola
7. ✅ Áreas com maior pobreza
8. ✅ Área mais propensa a crimes
9. ✅ Área com maior índice de dificuldade (subconsulta)
10. ✅ Área com mais crimes (subconsulta)

## 🚀 Como Executar

1. Clone o repositório:
```bash
git clone https://github.com/seu-usuario/Trabalho-Python-SQL-IBM.git
cd Trabalho-Python-SQL-IBM
```

2. Instale as dependências:
```bash
pip install pandas ipython-sql prettytable
```

3. Abra o Jupyter Notebook:
```bash
jupyter notebook mod5_final_project(1).ipynb
```

4. Execute as células em ordem

## 📂 Estrutura do Projeto

```
Trabalho-Python-SQL-IBM/
├── README.md
├── mod5_final_project(1).ipynb    # Notebook principal
├── ChicagoCensusData.csv          # Dados do censo
├── ChicagoPublicSchools.csv       # Dados das escolas
├── ChicagoCrimeData.csv           # Dados de crimes
└── FinalDB.db                     # Banco SQLite (gerado)
```

## 📊 Exemplos de Consultas SQL

### Área mais propensa a crimes:
```sql
SELECT COMMUNITY_AREA_NUMBER 
FROM CHICAGO_CRIME_DATA 
GROUP BY COMMUNITY_AREA_NUMBER 
ORDER BY COUNT(*) DESC 
LIMIT 1
```

### Área com maior índice de dificuldade:
```sql
SELECT COMMUNITY_AREA_NAME 
FROM CENSUS_DATA 
WHERE HARDSHIP_INDEX = (SELECT MAX(HARDSHIP_INDEX) FROM CENSUS_DATA)
```

## 👨‍💻 Autor

**Henrique Luza**

## 📜 Créditos

- Curso: IBM Data Science Professional Certificate
- Autores originais: Hima Vasudevan, Rav Ahuja, Ramesh Sannareddy
- Contribuidores: Malika Singla, Abhishek Gagneja

## 📄 Licença

Este projeto é parte do material educacional da IBM e está sujeito aos termos de uso do curso.

---

<p align="center">
  <b>© IBM Corporation 2023. Todos os direitos reservados.</b>
</p>
