# Honeypot SSH com Cowrie

Laboratório pessoal de um honeypot SSH de média interação, montado em máquinas
virtuais isoladas. Um servidor-isca que se passa por um Linux mal protegido,
registra cada tentativa de invasão e grava a sessão inteira do atacante.

## A ideia

Um honeypot é um sistema feito para ser invadido. Como nenhum usuário legítimo
tem motivo para acessá-lo, qualquer interação já é suspeita — um detector com
quase zero falso positivo.

## Arquitetura

    [ Host Ubuntu ] — VirtualBox
          │
          └── rede interna "labnet" (isolada da internet e da rede de casa)
                 │                              │
          [ Honeypot ]                     [ Kali ]
          10.10.10.10                      10.10.10.20
          Ubuntu + Cowrie   ◄── ataque ──  (atacante / teste)
          porta 22 → 2222

## Stack

- VirtualBox — virtualização e rede interna isolada
- Ubuntu Server — host do honeypot
- Cowrie — honeypot SSH/Telnet de média interação
- Kali Linux — máquina atacante (testes)
- iptables — redirecionamento da porta 22 para a 2222

## Como funciona

- O Cowrie escuta na porta 2222; o iptables redireciona a porta 22 para ele.
- Roda como usuário sem privilégios (princípio do menor privilégio).
- Aceita um conjunto de senhas fracas plausíveis e recusa o resto.
- Registra conexões, logins e comandos em texto e em JSON, e grava cada sessão
  como um "vídeo" de terminal (reproduzível com o playlog).

## O que aprendi

- Engano como camada de defesa
- Isolamento de rede
- Princípio do menor privilégio
- Coleta e leitura de logs

## Ética e isolamento

Todo o projeto rodou em ambiente 100% isolado — rede interna, sem contato com a
internet ou com a rede doméstica. Um honeypot é puramente defensivo: observa e
registra, nunca ataca de volta. Qualquer teste ofensivo foi feito somente contra
a própria máquina do laboratório.

## Autor

Lucas Mendes — [GitHub](https://github.com/lucrilhos) · [LinkedIn](https://www.linkedin.com/in/lucas-mendes-473678339)
