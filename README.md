# 🛡️ Cibersegurança: Simulação de Phishing com SEToolkit

[![Autor](https://img.shields.io/badge/Autor-Philippe%20Correia-blue.svg)](https://github.com/Philippe-C-S-Brito)
![Kali Linux](https://img.shields.io/badge/OS-Kali_Linux-557C94?logo=kali-linux&logoColor=white)
![Security](https://img.shields.io/badge/Cybersecurity-Phishing_Simulation-red)
![Tool](https://img.shields.io/badge/Ferramenta-SET_Toolkit-black)
![Formação Cybersecurity](https://img.shields.io/badge/Desafio-DIO-00E676)

> **⚠️ AVISO LEGAL:** Este projeto tem fins estritamente **educacionais e de pesquisa**. A simulação foi realizada em um ambiente controlado e ético como parte de um desafio prático de cibersegurança da plataforma DIO. A utilização dessas técnicas sem o consentimento explícito do alvo é ilegal e antiética. O objetivo principal é entender as mecânicas dos ataques de engenharia social para desenvolver estratégias de defesa mais robustas.

---

## 📋 Descrição do Projeto

Este projeto demonstra a execução de um ataque de **Phishing** utilizando a ferramenta **Social-Engineer Toolkit (SET)**, nativa do Kali Linux. O objetivo da simulação é criar uma página falsa idêntica à tela de login do Facebook para capturar credenciais (usuário e senha) inseridas por uma vítima em um ambiente de rede controlado.

A prática consolida os conceitos de vulnerabilidades baseadas no fator humano (Engenharia Social) e expõe a facilidade com que interfaces legítimas podem ser clonadas para fins maliciosos, reforçando a necessidade de conscientização em segurança da informação (Security Awareness).

---

## 🎯 Objetivos de Aprendizagem

* Compreender e aplicar conceitos de Engenharia Social em cenários práticos.
* Manipular a ferramenta `setoolkit` para clonagem de aplicações web e interceptação de requisições HTTP (POST/GET).
* Analisar o tráfego de rede e a extração de dados sensíveis em texto plano.
* Documentar o raciocínio técnico e as etapas de um teste de intrusão (Pentest) de forma clara e profissional.

---

## 🛠️ Ambiente e Ferramentas Utilizadas

* **Sistema Operacional:** Kali Linux (Máquina Virtual)
* **Framework:** Social-Engineer Toolkit (SET)
* **Vetor de Ataque:** Credential Harvester (Coletor de Credenciais) via Web Cloning.

---

## 🚀 Passo a Passo da Execução (Proof of Concept)

Abaixo, detalho o fluxo de configuração e execução do ataque no terminal do Kali Linux.

### 1. Iniciando o Vetor de Engenharia Social
Ao executar o `setoolkit` com privilégios de root, acessamos o menu principal e selecionamos a opção de ataques focados em engenharia social.
* **Comando/Opção:** `1) Social-Engineering Attacks`

![Menu Principal SET](imagens/selecionando_engenharia_social.png)

### 2. Selecionando o Vetor de Ataque Web
Como o objetivo é clonar uma página da internet, direcionamos o ataque para aplicações web.
* **Comando/Opção:** `2) Website Attack Vectors`

![Vetor Web](imagens/selecionando_website_attack_vectors.png)

### 3. Configurando o Coletor de Credenciais (Credential Harvester)
Esta técnica permite hospedar a página clonada na máquina do atacante e interceptar os dados submetidos pelo usuário na página falsa.
* **Comando/Opção:** `3) Credential Harvester Attack Method`

![Credential Harvester](imagens/selecionando_credential_attack.png)

### 4. Clonando o Site Alvo
Optamos por clonar o site diretamente a partir de sua URL original, garantindo a fidelidade visual da página para enganar a vítima.
* **Comando/Opção:** `2) Site Cloner`

![Site Cloner](imagens/selecionando_site_cloner.png)

### 5. Configuração de IP e Definição da URL
Nesta etapa, definimos o endereço IP da máquina atacante (para onde os dados da requisição POST serão enviados) e informamos a URL do alvo que será clonado (neste caso, `http://www.facebook.com/`).

![Configuração de IP](imagens/configurando_ip.png)
![Clonando o Site](imagens/clonando_site.png)

O `setoolkit` inicia o serviço na porta 80 e aguarda a interação da vítima.

![Serviço Ativo](imagens/setoolkit_funcionando.png)

### 6. Captura e Análise de Tráfego
Quando a "vítima" acessa o IP do atacante através do navegador e insere suas credenciais, o servidor Apache embutido no SET intercepta a requisição. A ferramenta exibe as requisições HTTP GET iniciais e, posteriormente, captura os dados trafegados via método POST.

![Acesso da Vítima](imagens/acesso_capturado.png)

O terminal extrai os parâmetros do formulário identificando campos correspondentes a "usuário" e "senha", demonstrando o comprometimento dos dados.

![Credenciais Capturadas](imagens/captura_realizada.png)

---

## 🛡️ Contramedidas e Defesa

Entender o ataque é o primeiro passo para a defesa. Para mitigar riscos de Phishing, recomenda-se:

1.  **Atenção à URL:** Sempre verificar a barra de endereços do navegador. Páginas de phishing geralmente utilizam domínios com erros de digitação intencionais (Typosquatting) ou IPs diretos sem certificado SSL/TLS válido.
2.  **Autenticação Multifator (MFA):** A implementação de MFA (Token, SMS, Autenticadores) invalida o uso de senhas vazadas, pois o atacante precisará de um segundo fator de validação dinâmico.
3.  **Gerenciadores de Senha:** Estes softwares geralmente não preenchem automaticamente credenciais em domínios que não correspondem ao site legítimo salvo no cofre.
4.  **Treinamento Corporativo:** A principal vulnerabilidade explorada pela Engenharia Social é humana. Campanhas de conscientização são a linha de defesa mais eficaz.

---
*Desenvolvido por Philippe Correia - Focado em disseminar conhecimento e fortalecer as práticas de Cibersegurança.*