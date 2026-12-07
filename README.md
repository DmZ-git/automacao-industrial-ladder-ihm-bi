# Simulação de automação industrial com CLP e IHM em Python

Simulador de uma planta de produção em batelada, com lógica modular inspirada em um programa Ladder. O projeto reproduz o ciclo de operação de um CLP por varreduras (*scan*) e permite exercitar sequências, intertravamentos, alarmes e estados seguros sem equipamento físico.

## O que o projeto demonstra

- Separação entre lógica de controle, modelo simplificado da planta, painel do operador e registro de dados.
- Sequenciamento de etapas de produção e limpeza CIP.
- Tratamento de emergência, permissivos e falhas com comportamento seguro.
- Registro do estado atual e do histórico do processo em CSV, que pode ser explorado em Excel ou em ferramentas de BI.

A simulação pode servir como base didática para discutir supervisão industrial, rastreabilidade e prototipagem de interfaces. Ela não substitui um CLP de segurança nem foi descrita como integração validada com uma planta real.

## Executar

Requer Python 3.

```bash
python main.py --ciclos 100
```

Para manter a simulação em execução contínua:

```bash
python main.py
```

O painel simulado é lido de `painel_operador.json`; os registros são gravados em `output/`. Consulte o código e as instruções do repositório para opções de varredura e teste offline.

## Aplicação possível

Uma interface supervisória de baixo custo pode ajudar a visualizar estados, alarmes e tendências em uma bancada didática ou protótipo. Uma implantação industrial real exigiria integração apropriada com CLP, protocolos e requisitos de segurança da instalação.

## Tecnologias

Python · lógica Ladder/CLP · simulação de processo · CSV · IHM/supervisório
