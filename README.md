# fisica-delegua

Operações de física em português, escrito em Delégua e distribuído como pacote da [Pacoteca](https://github.com/DesignLiquido/pacoteca-api) (`fisica`).

Por ser escrito só em Delégua, o mesmo código serve ao `deldel` (o interpretador de Delégua escrito em Delégua, do [delegua-delegua](https://github.com/DesignLiquido/delegua-delegua)) e às demais realizações. A interface segue a do pacote npm [`@designliquido/delegua-fisica`](https://github.com/DesignLiquido/delegua-fisica), que o delegua-node usa para `importar ... de "fisica"`.

## Uso

```delegua
importar tudo como fisica de "fisica"

escreva(fisica.velocidadeMedia(100, 20))      // 5
escreva(fisica.aceleracao(30, 10, 15, 5))     // 2
escreva(fisica.mrufh(0, 2, 3)[0])             // Função: 0+(2)*t<br>Posições: 0,2,4,6
```

## Funções (cinemática)

| Função | Descrição |
|---|---|
| `velocidadeMedia(intervaloDeslocamento, intervaloTempo)` | Deslocamento / tempo. |
| `deltaS(s0, s)` | Deslocamento, `s - s0`. |
| `deltaT(t0, t)` | Intervalo de tempo, `t - t0`. |
| `aceleracao(velocidadeFinal, velocidadeInicial, tempoFinal, tempoInicial)` | Aceleração média, `(vf - vi) / (tf - ti)`. |
| `mrufh(s0, v, t)` | Movimento retilíneo uniforme: vetor com um texto `"Função: s0+(v)*t<br>Posições: p0,p1,..."`, com as posições `s0 + v·i` para `i` de 0 a `t`. |
| `mruv(s0, s, a)` | Movimento uniformemente variado (Torricelli, partindo do repouso): vetor das velocidades `√(2·a·(i - s0))` para `i` de 0 a `s - 1`; radicandos negativos dão `NaN`. |

## Testes

```sh
deldel testar testes        # ou: delegua testar
```

Os testes usam o pacote [`testes`](https://github.com/DesignLiquido/testes-delegua); para o `deldel`, instale-o (ou ligue-o) em `pacotes/llvm/testes`.
