# GG — Gestão de Gente (`GG_Folha`) 👥🏥

> *Tecnologia para gerir, sensibilidade para cuidar.*

![Licença MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-teal.svg)
![Foco SUS](https://img.shields.io/badge/Foco-RH%20de%20Unidades%20do%20SUS-009739.svg)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-green.svg)
![MySQL](https://img.shields.io/badge/Database-MySQL-blue.svg)
<!-- Após vincular a release v1.0.0 ao Zenodo, substitua XXXXXXX pelo número do seu DOI e descomente a linha abaixo:
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)
-->

O **GG — Gestão de Gente (`GG_Folha`)** é um sistema web **gratuito e de código aberto** para gestão de pessoas, controle de frequência e emissão automatizada de folhas de ponto, implantado em produção no setor de **Recursos Humanos do Hospital Presidente Vargas (São Luís-MA)** e disponibilizado sob licença **MIT** para adoção livre por outros hospitais, ambulatórios, policlínicas e unidades do **Sistema Único de Saúde (SUS)**.

Projetado para rodar **100% em rede local**, sem custos de licenciamento ou mensalidades em nuvem, o sistema substitui planilhas manuais por um fluxo digital ágil, organizado e auditável para o dia a dia do RH hospitalar.

---

## 🎯 Sobre o Projeto

O **GG (Gestão de Gente)** nasceu da ideia de que por trás de cada batida de ponto existe uma história, um esforço e uma meta. Como ferramenta de apoio à gestão de pessoas na saúde pública, seu propósito é simplificar rotinas operacionais repetitivas — como emissão de folhas de frequência, controle de escalas, férias e aniversariantes — liberando a equipe de RH para o cuidado humano e a gestão estratégica.

---

## ✨ Principais Funcionalidades

- 🔐 **Autenticação e Gestão de Usuários**: Login com controle de sessão (`express-session`) e gerenciamento de contas administrativas do setor de RH.
- 👥 **Gestão Completa de Colaboradores (Ativos e Inativos)**: Cadastro, edição, busca rápida (por nome, matrícula, cargo ou setor), paginação e separação entre servidores ativos e inativos.
- 📋 **Emissão de Folhas de Ponto (A4)**: Geração padronizada de folhas de frequência filtradas por **Unidade/Setor** e **Mês/Ano**, prontas para impressão.
- 📊 **Dashboard Estratégico**: Indicadores em tempo real da força de trabalho por unidade, cargo e vínculo.
- 🏖️ **Relatórios e Impressões**: Listagens prontas para impressão de servidores, programação de **Férias** e mural de **Aniversariantes** (mês atual e próximo mês).
- 🏛️ **Personalização Institucional**: Configuração dinâmica do nome da unidade, CNPJ, endereço, logotipo (usado no cabeçalho das folhas de ponto), cargos, unidades de lotação/exercício, vínculos e cargas horárias.
- ☁️ **Backup Instantâneo em Excel (`.xlsx`)**: Exportação em tempo real dos dados do MySQL para planilha Excel com um clique.

---

## 💻 Requisitos Mínimos de Hardware, Software e Rede

### Servidor Local (Setor de RH / CPD)
| Item | Mínimo | Recomendado |
| :--- | :--- | :--- |
| **Processador** | Dual-Core 2.0 GHz | Quad-Core (Intel i3/i5 ou equivalente) |
| **Memória RAM** | 2 GB | 4 GB ou superior |
| **Armazenamento** | 500 MB livres | 2 GB livres (SSD recomendado para MySQL) |
| **Sistema Operacional** | Windows 10/11 ou Linux (Ubuntu/Debian) | Windows 10/11 Pro ou Ubuntu Server 22.04+ LTS |
| **Software Base** | [Node.js](https://nodejs.org/) v18+ e MySQL Server 5.7+ / 8.0+ | Node.js v20 LTS e MySQL 8.0+ |

### Estações Clientes e Rede
- **Estações do RH:** Qualquer computador na rede local com navegador atualizado (Chrome, Edge ou Firefox) — sem instalação local.
- **Rede Local (LAN):** Configure IP fixo no servidor (ou hostname amigável como `collab-rh`) e libere a porta **TCP `3000`** no Firewall do servidor apenas para a rede/VLAN do setor de RH.

---

## 🔒 Segurança e Boas Práticas de LGPD no RH

Como o sistema gerencia dados pessoais de servidores e colaboradores (nome, matrícula, contato, data de nascimento e lotação), recomenda-se adotar na unidade:

1. **Operação Exclusiva em Rede Local:** Mantenha o servidor e o banco MySQL restritos à intranet do hospital, sem exposição direta à internet pública.
2. **Troca Imediata da Senha Padrão:** Após o primeiro acesso (`admin` / `admin`), crie usuários individuais para os operadores do RH e altere/remova a senha inicial imediatamente.
3. **Guarda Segura dos Backups:** Armazene os arquivos `.xlsx` gerados pelo botão **Backup** em mídia/pasta restrita ao setor de RH com controle de acesso.
4. **Higienização de Credenciais:** Mantenha o arquivo `.env` (ignorado pelo Git) protegido no servidor com senha forte no MySQL.

---

## 📦 Instalação Local (Passo a Passo Enxuto)

1. **Clone ou baixe o repositório:**
   ```bash
   git clone https://github.com/jeffersondantas1982/GG_Folha.git
   cd GG_Folha
   ```
2. **Instale as dependências** (no terminal ou dando duplo clique em `INSTALAR.bat` no Windows):
   ```bash
   npm install
   ```
3. **Configure o arquivo `.env`** na raiz do projeto (copiando o modelo `.env.example`):
   ```env
   DB_HOST=localhost
   DB_USER=root
   DB_PASS=sua_senha_mysql
   DB_NAME=folha_pv
   ```
4. **Crie o banco de dados e as tabelas** (garantindo que o MySQL esteja em execução — no Windows pode usar `START_MYSQL_SERVICE.bat` e `EXECUTAR_MIGRACAO.bat`):
   ```bash
   mysql -u root -p < util/schema.sql
   node scripts/migrate.js
   ```
5. **Inicie o servidor** (via `START.bat` no Windows ou comando abaixo):
   ```bash
   npm start
   ```
6. **Acesse no navegador:** `http://localhost:3000` (ou `http://<IP-DO-SERVIDOR>:3000` nas demais estações do RH).

> [!NOTE]
> Para instruções detalhadas de uso diário e configuração de rede/hostname (`collab-rh`), consulte também:
> - 📖 [**Manual do Usuário**](MANUAL_USUARIO.md)
> - 🛠️ [**Guia de Implantação Técnica**](GUIA_IMPLANTACAO.md)

---

## 🗂️ Estrutura de Dados e Tecnologias

O sistema utiliza banco de dados **MySQL** (`folha_pv`, esquema em [`util/schema.sql`](util/schema.sql)) com as tabelas:
- **`professionals`**: Cadastro completo de colaboradores ativos e inativos.
- **`users`**: Credenciais de acesso administrativo do RH.
- **`settings`**: Configurações dinâmicas da instituição, logotipo, cargos, unidades e vínculos.

**Stack:** Node.js • Express • MySQL (`mysql2`) • EJS • Tailwind CSS • Multer • SheetJS (`xlsx`) • `express-session`.

---

## 📚 Como Citar este Software

Se você utilizar ou adaptar o **GG — Gestão de Gente (`GG_Folha`)** em sua unidade de saúde ou trabalho acadêmico, utilize a referência abaixo (também disponível no botão **"Cite this repository"** do GitHub via [`CITATION.cff`](CITATION.cff)):

### Padrão ABNT (NBR 6023:2018)
> DANTAS, Jefferson Carvalho. **GG — Gestão de Gente (`GG_Folha`)**: Sistema Aberto de Gestão de Pessoas e Folhas de Ponto para Recursos Humanos de Unidades de Saúde (SUS). Versão 1.0.0. São Luís: Hospital Presidente Vargas; Zenodo, 2026. Software. Disponível em: https://github.com/jeffersondantas1982/GG_Folha. DOI: `https://doi.org/10.5281/zenodo.XXXXXXX` *(substituir após emissão do DOI no Zenodo)*.

### BibTeX
```bibtex
@software{dantas_2026_gg_folha,
  author       = {Dantas, Jefferson Carvalho},
  title        = {{GG — Gestão de Gente (GG\_Folha): Sistema Aberto de Gestão de Pessoas e Folhas de Ponto para Recursos Humanos de Unidades de Saúde (SUS)}},
  version      = {1.0.0},
  year         = {2026},
  publisher    = {Zenodo},
  url          = {https://github.com/jeffersondantas1982/GG_Folha},
  doi          = {10.5281/zenodo.XXXXXXX}
}
```

---

## 👨‍💻 Autor e Contexto Institucional

- **Autor e Desenvolvedor Fullstack:** [Jefferson Carvalho Dantas](https://www.linkedin.com/in/jeffersondantas/) — ORCID: [0000-0002-1446-3896](https://orcid.org/0000-0002-1446-3896)
- **Implantação em Produção:** Setor de Recursos Humanos e Departamento de Informática — **Hospital Presidente Vargas** (São Luís-MA, SUS)
- **Repositório Oficial:** [github.com/jeffersondantas1982/GG_Folha](https://github.com/jeffersondantas1982/GG_Folha)

---

## ⚖️ Licença

Este projeto é distribuído sob a licença **MIT** — veja o arquivo [LICENSE](LICENSE) para detalhes. Qualquer hospital ou unidade do SUS pode instalar, utilizar e adaptar o sistema livremente, mantendo os créditos de autoria.
