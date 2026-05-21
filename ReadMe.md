# Simulação - Álbum da Copa 2026

Projeto feito acompanhando o vídeo do Téo Calvo do canal teomewhy.
A ideia foi responder uma pergunta simples: quanto custa completar o álbum da Copa comprando pacotinhos, sem trocar figurinha nenhuma? E depois, como o gasto muda se várias pessoas compram juntas?

---

## Resultados:

**Caso 1: uma pessoa, sem trocas:**

- Mediana: ~R$ 7.105 só em pacotes
- Total com o álbum: ~R$ 7.180

**Caso 2: grupo de pessoas comprando juntas:**

- O gasto por pessoa cai conforme o grupo cresce.
- Simulado de 1 a 9 pessoas distribuindo as repetidas entre si.

---

## Como funciona:

Cada simulação usa **Monte Carlo**: o processo de comprar pacotes é repetido 10.000 vezes para ter uma estimativa confiável da mediana de gastos.

Parâmetros usados:
- Figurinhas no álbum: 980
- Figurinhas por pacote: 7
- Valor do pacote: R$ 7,00
- Valor do álbum: R$ 75,00

## Como rodar:

```bash
pip install matplotlib seaborn pandas
python simulacao_album.py
```

---

## Tecnologias:
- Python
- Pandas
- Matplotlib
- Seaborn

## Créditos:
Projeto baseado no vídeo do **Téo Calvo** — [teomewhy no YouTube](https://www.youtube.com/@teomewhy)