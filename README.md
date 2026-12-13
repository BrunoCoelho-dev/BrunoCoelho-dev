# HashCheck v1 — como rodar

## O que é
Primeira versão do app HashCheck, em Python. Calcula o hash de um arquivo, mostra na tela, consulta o VirusTotal (se tiver chave) e salva o histórico.

## Arquivos
- `hashcheck.py` — o programa
- `historico.json` — criado sozinho na primeira verificação

## Como rodar
```bash
cd app-hashcheck
python3 hashcheck.py arquivo.pdf
```

Só o hash, sem consultar o VirusTotal:
```bash
python3 hashcheck.py arquivo.pdf
```

Com consulta no VirusTotal:
```bash
export VT_API_KEY="sua_chave_aqui"
python3 hashcheck.py arquivo.pdf --virustotal
```

Ver o histórico:
```bash
python3 hashcheck.py --historico
```

## Precisa instalar algo?
Só para a consulta no VirusTotal:
```bash
pip install requests
```
O cálculo do hash usa só a biblioteca padrão do Python (`hashlib`).

## Teste seguro
Teste com um arquivo comum, como um PDF ou uma foto. Não teste com malware real.

## O que vem depois (versão 2)
- Interface com botões (em vez de linha de comando)
- Verificar vários arquivos de uma pasta de uma vez
- Exportar o relatório

## Conceitos de lógica usados aqui
- Funções: `calcular_hashes`, `consultar_virustotal`, `salvar_historico`
- Condição: `if/elif/else` para decidir o status (limpo / suspeito / malicioso)
- Repetição: `while True` lendo o arquivo em blocos de 64 KB
- Arquivo JSON para guardar o histórico
