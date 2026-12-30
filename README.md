# 🔥 SmartGas — Sistema Inteligente de Monitoramento de Gás

---

## 📌 Sobre o projeto

O **SmartGas** é um projeto de Trabalho de Conclusão de Curso (TCC) que propõe uma solução tecnológica para o monitoramento e o controle do gás de cozinha, utilizando sensores, componentes eletrônicos e uma interface web.

O projeto busca contribuir para a segurança doméstica, auxiliando na identificação de possíveis vazamentos, no acompanhamento da quantidade de gás disponível no botijão e no controle de componentes do sistema.

A solução integra um protótipo físico a uma aplicação web, reunindo funcionalidades de monitoramento, automação e visualização de informações em uma única plataforma.

## 🎯 Objetivos

- Identificar possíveis vazamentos de gás por meio de sensores.
- Emitir alertas sonoros em situações de vazamento detectado.
- Realizar o fechamento automático da válvula em resposta a vazamentos.
- Monitorar o peso do botijão para auxiliar na estimativa da quantidade de gás restante.
- Utilizar medições de pressão para complementar o acompanhamento do gás.
- Permitir o controle da válvula por meio de uma interface web.
- Registrar informações históricas do sistema para consulta.

## ⚙️ Funcionalidades implementadas

| Funcionalidade              | Descrição                                                                                    |
| --------------------------- | -------------------------------------------------------------------------------------------- |
| Detecção de gás             | Utiliza um sensor para identificar a presença de gás no ambiente monitorado.                 |
| Alerta sonoro               | Aciona um buzzer quando um vazamento é detectado.                                            |
| Fechamento automático       | Controla o mecanismo responsável pelo fechamento da válvula em situações de vazamento.       |
| Monitoramento do peso       | Utiliza uma célula de carga e o módulo HX711 para realizar medições do peso do botijão.      |
| Monitoramento de pressão    | Utiliza um sensor de pressão para complementar a avaliação da quantidade de gás disponível.  |
| Controle pela interface web | Permite comandar a válvula por meio do sistema web.                                          |
| Histórico de dados          | Registra informações relacionadas ao monitoramento utilizando comunicação ESP-NOW.           |
| Interface web               | Disponibiliza páginas para navegação, cadastro, login, instruções e apresentação do projeto. |

## 🛠️ Tecnologias e componentes

### Hardware e sistemas embarcados

- **ESP32:** microcontrolador utilizado na integração dos componentes eletrônicos.
- **Sensor de gás:** responsável pela detecção de possíveis vazamentos.
- **Buzzer:** utilizado para a emissão de alertas sonoros.
- **Célula de carga e HX711:** utilizados para a medição do peso do botijão.
- **Sensor de pressão:** utilizado para obter informações sobre a pressão do sistema.
- **Válvula e mecanismo de acionamento:** utilizados para o controle do fluxo de gás.
- **Bomba de ar:** componente utilizado no protótipo.
- **ESP-NOW:** protocolo de comunicação utilizado na troca de informações entre dispositivos compatíveis.

### Desenvolvimento web

- **HTML5:** estruturação das páginas.
- **CSS3:** estilização e responsividade da interface.
- **JavaScript:** implementação de funcionalidades e interações da aplicação.
- **Vercel:** hospedagem da versão web publicada.

## 📂 Estrutura do repositório

```text
smartGas/
├── Cadastro/       # Páginas de cadastro
├── Equipe/         # Informações sobre a equipe
├── Instruções/     # Orientações sobre o projeto
├── Jogo/           # Seção de jogo educativo
├── Login/          # Páginas de autenticação
├── Produto/        # Apresentação do produto
├── Refs/           # Referências do projeto
├── assets/
│   └── img/        # Imagens e recursos visuais
├── css/            # Folhas de estilo
├── js/             # Scripts JavaScript
├── software/       # Interface do sistema de monitoramento
└── index.html      # Página inicial
```

## 🚀 Como executar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/aleeCoutinho/smartGas.git
```

### 2. Acesse a pasta

```bash
cd smartGas
```

### 3. Execute a aplicação

A aplicação web pode ser executada localmente utilizando a extensão **Live Server** no Visual Studio Code:

1. Abra a pasta do projeto no VS Code.
2. Instale a extensão Live Server, caso ainda não esteja instalada.
3. Abra o arquivo `index.html`.
4. Clique em **Open with Live Server**.

A página inicial será aberta no navegador.

**Observação:** a execução da interface web não configura automaticamente a comunicação com o hardware. As funcionalidades que dependem do protótipo físico exigem os componentes e a configuração correspondente.

## 🌐 Demonstração

Acesse a versão publicada do projeto:

[**SmartGas — Aplicação Web**](https://smart-gas-gamma.vercel.app/)

## 🔒 Segurança

O SmartGas foi desenvolvido com foco na identificação de possíveis vazamentos e no apoio ao monitoramento do gás de cozinha.

O protótipo possui finalidade acadêmica e experimental. Ele não substitui equipamentos certificados, inspeções técnicas ou procedimentos de segurança para instalações de gás. Seu uso não deve ser considerado uma garantia de prevenção de acidentes.

## 🎓 Contexto acadêmico

Este projeto foi desenvolvido como Trabalho de Conclusão de Curso (TCC), integrando conhecimentos de desenvolvimento web, programação, eletrônica e sistemas embarcados.

A proposta é explorar a aplicação da tecnologia na automação residencial, buscando oferecer uma solução que contribua para o monitoramento do gás de cozinha e para a segurança no ambiente doméstico.

## 👥 Equipe

Consulte a página [Equipe](https://github.com/aleeCoutinho/smartGas/tree/main/Equipe) para conhecer os integrantes do projeto.

## 📄 Licença

Este repositório não especifica uma licença de distribuição. Consulte os responsáveis pelo projeto antes de reutilizar ou redistribuir seu código e seus materiais.
