# Simulando um Ataque de Brute Force com Medusa e Kali Linux

## Descrição do Projeto

Este projeto foi desenvolvido como parte do desafio da DIO com foco em conceitos de cibersegurança, brute force, enumeração de serviços e autenticação em ambientes vulneráveis.

O objetivo foi criar um laboratório controlado utilizando máquinas virtuais para simular ataques de força bruta com a ferramenta Medusa no Kali Linux, utilizando serviços vulneráveis do Metasploitable 2.

> ⚠️ Todos os testes foram realizados exclusivamente em ambiente controlado para fins educacionais.

---

# Objetivos de Aprendizagem

- Compreender ataques de brute force
- Utilizar Kali Linux em auditorias de segurança
- Utilizar o Medusa para autenticação automatizada
- Realizar enumeração SMB
- Simular password spraying
- Validar acessos encontrados
- Reconhecer vulnerabilidades comuns
- Aplicar medidas de mitigação
- Documentar processos técnicos no GitHub

---

# Ferramentas Utilizadas

| Ferramenta | Função |
|---|---|
| Kali Linux | Máquina atacante |
| Metasploitable 2 | Máquina vulnerável |
| Medusa | Ataques de brute force |
| Nmap | Enumeração de portas e serviços |
| enum4linux | Enumeração SMB |
| smbclient | Validação SMB |
| VirtualBox | Virtualização |

---

# Estrutura do Laboratório

## Máquina Atacante

Kali Linux

## Máquina Alvo

Metasploitable 2

## Configuração de Rede

As duas máquinas foram configuradas utilizando:

```txt
Host-Only Adapter