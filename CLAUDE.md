# Fase da luminescência no domínio da frequência: contexto e decisões

Resumo das discussões e decisões sobre a física e o código deste repositório.
Última atualização: 2026-12-15.

## Convenções de trabalho

- **Todo o código em inglês**: nomes, comentários, mensagens de erro e textos de gráficos. Vale para código novo e para trechos sugeridos no chat. As explicações e este arquivo ficam em português.
- `fit_labrador.py` e `teste_mu.py` são anteriores a essa regra e ainda estão em português.
- Ao tomar uma nova decisão sobre a física ou o código, atualizar este arquivo.

## O experimento

A excitação é modulada em uma frequência `f`, e mede-se o atraso de fase entre a luminescência da partícula e o laser. A curva fase × frequência é ajustada à Eq. 18 de Labrador-Páez et al. (*J. Phys. Chem. Lett.* 2023, 14, 3436) para obter as taxas do sistema Yb/Er:

    Phi(w) = arctan(w/k31) + arctan(w/k5') + arctan( r*a21 / (1 + r + a21²) ),   a21 = w/k21'

| Parâmetro | Significado |
|---|---|
| k31 | taxa do nível emissor (verde, ⁴S₃/₂) |
| k5' | taxa efetiva do sensitizador (Yb ²F₅/₂) |
| k21' | taxa efetiva do nível intermediário (⁴I₁₁/₂) |
| r | k21/k21', entre 0 e 1 |

**Sinal:** a diferença de fase (partícula − laser) é negativa. O ajuste usa o atraso, com sinal positivo.

## Dados

- Pasta `30particles/`, com 31 frequências de 1 Hz a 1 MHz. Apesar do nome, só há dados de **uma partícula** (p1).
  - `exc_laser40mA_counts18k/`: referência do laser.
  - `p1_lum_laser800mA_counts60k/`: luminescência da partícula 1.
- Os `.npy` são usados na análise. O nome do arquivo traz a frequência (`fg...Hz`), a amplitude e o offset.
- Tempo em microssegundos. Cada curva usa 196 pontos (200, menos 2 em cada borda), cerca de 1,96 período (1,63 a 1,72 a partir de 500 kHz).
- Repetições: 20 até 700 Hz. De 1 kHz em diante, 40 para o laser e 100 (1 a 7 kHz) ou 1000 (a partir de 10 kHz) para a partícula.

## Arquivos

| Arquivo | Função |
|---|---|
| `Phase_Shift_Many_Particles.ipynb` | análise principal: fasores, diferença de fase, gráfico; executa os dois scripts abaixo |
| `treament_tcspc_data.py` | leitura dos dados, FFT, média e erro dos fasores |
| `fit_labrador.py` | ajuste da Eq. 18; carrega, ordena e pareia os dados por conta própria |
| `teste_mu.py` | simulação do viés causado pela modulação profunda |
| `snr_aux_functions.py` | SNR e gráficos; contém **cópias antigas** de funções de `treament_tcspc_data.py` |

## Decisões aplicadas

### 1. Ordenar e parear laser e partícula por frequência
- **Problema:** `os.walk` não garante ordem, e a subtração era feita por posição. 23 das 31 frequências usavam o laser de outra frequência (por exemplo, partícula em 20 Hz com laser em 1 MHz). Era essa a causa dos pontos espalhados no gráfico, e não o unwrap.
- **Por que passou despercebido:** a verificação somava as diferenças de frequência. Essa soma é zero para qualquer reordenação da mesma lista.
- **Solução:** ordenar as listas por `freq` logo após o carregamento e comparar com `np.array_equal`, com `raise ValueError` se não baterem.
- O `fit_labrador.py` nunca teve esse problema.

### 2. Unwrap só em ordem crescente de frequência
- `np.unwrap` compara cada ponto com o anterior, então depende da ordem.
- A diferença é levada para (−π, π] e depois passa pelo `np.unwrap`. Isso só falha se a fase mudar mais de π entre frequências vizinhas; aqui o maior passo é de ~0,7 rad.

### 3. Erro da fase calculado pelos fasores
- **Problema:** o desvio padrão dos ângulos satura quando o sinal é só ruído (máximo de ~3,3° com 1000 repetições), o que subestimava o erro em alta frequência.
- **Solução:** `phase_error` = desvio da componente perpendicular ao fasor médio / √n / amplitude média.
- O desvio é o amostral (`ddof=1`), porque a fase média vem dos mesmos dados. Aumenta o erro em 2,6% com 20 repetições e 0,05% com 1000; o ajuste não muda.
- É uma aproximação para erros pequenos. Em 1 MHz (~26°), ler como "fase indeterminada".

### 4. Gráfico em graus
- Os cálculos são em radianos; a conversão com `np.rad2deg` é feita só no gráfico, na fase e no erro.

## Decisão adiada: fase na frequência exata

- A janela não tem um número inteiro de períodos, então o ponto da FFT mais próximo fica em ~1,02·f (~1,22·f em 500 kHz e 1 MHz, ~1,17·f em 700 kHz).
- **Efeito na fase:** até ~1,2° até 10 kHz, e ~9° em 500 kHz.
- **Efeito no ajuste**, trocando a FFT por um ajuste de seno (mínimos quadrados, 3 harmônicos) na frequência exata:

| | FFT (atual) | Frequência exata |
|---|---|---|
| k31 (s⁻¹) | 1,75×10⁵ | 1,72×10⁵ (−2%) |
| k5' (s⁻¹) | 1,02×10⁴ | 1,00×10⁴ (−2%) |
| k21' (s⁻¹) | 3,7×10³ | 4,5×10³ (+22%) |

- **Por que adiar:** o efeito é comparável ao piso de erro sistemático do ajuste (`SIGMA_SIST = 0.02` rad, ~1,1°) e cabe na incerteza atual.
- **Retomar se** for preciso reportar k21' ou r, usar dados a partir de 500 kHz ou reduzir `SIGMA_SIST`.
- Ao corrigir, mudar em **dois** lugares: `get_xf_yf_fund` (`treament_tcspc_data.py`) e `_fasor` (`fit_labrador.py`).

## Resultado atual do ajuste (partícula 1)

Corte em 15 kHz e SNR ≥ 3 dB: 21 pontos, de 1 Hz a 10 kHz.

| Parâmetro | Valor | Tempo |
|---|---|---|
| k31 | (1,75 ± 0,05)×10⁵ s⁻¹ | 5,7 µs |
| k5' | (1,02 ± 0,05)×10⁴ s⁻¹ | 98 µs |
| k21' | (3,7 ± 0,9)×10³ s⁻¹ | 273 µs |
| r | 0,15 (mal determinado) | |

χ² reduzido = 0,20. O valor abaixo de 1 indica que `SIGMA_SIST` é maior que os resíduos, não que o modelo esteja confirmado.

## Cuidados na interpretação

- **k31 e k5' são intercambiáveis** na Eq. 18. Chamar o maior de k31 é convenção; confirmar com uma medida independente (por exemplo, o decaimento do Yb).
- **k21' e r são mal determinados.** Não tirar conclusões fortes deles.
- **Modulação profunda:** a Eq. 18 supõe modulação pequena, mas a do laser é de ~73% (amplitude/média) em baixa frequência. Na simulação de `teste_mu.py`, ir de μ = 0,05 para μ = 1 muda k21' em −24% e quase não altera k31 e k5' (menos de 1%). O χ² continua baixo, então não denuncia o viés.
- **O ajuste depende do corte de frequência.** Incluir 20 kHz leva k31 a 2,33×10⁵ s⁻¹ e o χ² reduzido a 1,7.
- **A fase máxima é de ~−111°, em 20 kHz.** Acima disso ela volta em direção a zero, o que a Eq. 18 não prevê. Não é problema de unwrap.

## Questões em aberto

- **Sinal residual em alta frequência:** entre 200 e 300 kHz, a modulação da luminescência estaciona em ~0,2%, com fase de ~−73°. Hipóteses não testadas: luz espalhada do laser ou interferência eletrônica. Teste proposto: medir sem a partícula, nas mesmas condições.
- **Correntes diferentes** para laser (40 mA) e partícula (800 mA). Se a modulação for feita direto na corrente, verificar se a fase de referência muda com ela.

## Pendências menores no código

- `amp_error` em `get_mean_amp_and_phase` ainda usa o desvio dos módulos, subestimado quando há só ruído. O notebook não usa esse valor. Alternativa: `rotated.real.std() / np.sqrt(n)`.
- A versão antiga de `get_error_bar` continua comentada no notebook e pode ser apagada.
- Remover as funções duplicadas de `snr_aux_functions.py`.

## Como rodar

- Abrir o notebook na raiz do repositório e executar todas as células em ordem. Só o ajuste: `python fit_labrador.py`.
- Dependências: `numpy`, `scipy`, `matplotlib` e Jupyter. Testado com Python 3.13.9, numpy 2.3.5, scipy 1.16.3 e matplotlib 3.10.6.
- **Reiniciar o kernel** após editar um `.py`; senão, o notebook continua usando a versão antiga.
