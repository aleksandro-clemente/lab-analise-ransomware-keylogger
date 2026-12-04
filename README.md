# Simulação e Análise de Ransomware e Keylogger (Ambiente Educacional)

Este repositório documenta experimentos realizados em ambiente controlado (máquina virtual isolada) com o objetivo de compreender o funcionamento técnico dessas ameaças e estudar estratégias de detecção e defesa.

> **Aviso:** Todo o conteúdo aqui presente tem finalidade estritamente educacional.

## 📋 Objetivos do Projeto
* Compreender os mecanismos de criptografia de arquivos utilizados em ataques de Ransomware.
* Entender como funciona a captura de eventos de teclado (Keylogging) a nível de sistema.
* Identificar indicadores de comprometimento (IoCs) e medidas de mitigação.

## 🛠️ Estrutura do Repositório
* `/scripts`: Códigos-fonte utilizados nas simulações de laboratório.
* `/images`: Capturas de tela demonstrando o comportamento nos testes.

## 🛡️ Medidas de Prevenção e Defesa
* **Ransomware:** Rotinas regulares de backup (regra 3-2-1), princípio do menor privilégio, atualização constante de sistemas e soluções EDR/antivírus.
* **Keylogger:** Uso de autenticação multifator (MFA), monitoramento de processos em segundo plano, teclados virtuais para dados sensíveis e bloqueio de execução de scripts não assinados.