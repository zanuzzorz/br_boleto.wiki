### Códigos padrões adotados pela Gem

Como os bancos muitas vezes não seguem um padrão para os códigos utilizados na geração dos boletos, arquivos de remessa e retorno, então foi realizada uma padronização nos códigos dos bancos para facilitar no desenvolvimento e integração de novos bancos. A padronização foi realizada com base nos códigos da [FEBRABAN](https://github.com/Brunomm/br_boleto/tree/master/documentacoes_boletos/FEBRABAN) (Federação Brasileira de Bancos).

**Exemplo de um código padrão adotado pela Gem**

```ruby		
# Código de Multa :
# Default: 3
# Códigos padrões da GEM: 1 = Valor fixo, 2 = Percentual, 3 = Isento
def get_codigo_multa(code)
	"#{code}".adjust_size_to(1, '0', :right)
	equivalent_codigo_multa[code] || default_codigo_multa
end
# Código adotado pela FEBRABAN para identificação do tipo de pagamento de multa.
def equivalent_codigo_multa
	{
		'1' => '1', # Valor fixo
		'2' => '2', # Percentual
		'3' => '3', # Isento
	}
end
def default_codigo_multa
	'3'
end
```
Caso o banco não utilize algum dos padrões da gem, então ele deve sobreescrever o método do código desejado na conta (class BrBoleto::Conta) do banco.

**Exemplos de códigos que precisam ser alterados pelo bancos**

```ruby		
class Itau < BrBoleto::Conta::Base
	# Código para Multa, que representa a isenção de juros e multa deve ser '0'
	# Diferentemente do padrão da FEBRABAN que é '3'
	# Ou seja, se passar o código 3 deve considerar '0'
	def equivalent_codigo_multa
		super.merge({ '3' => '0','0' => '0' }) # NÃO REGISTRA A MULTA
	end
	def default_codigo_multa
		'0'
	end
end
```

```ruby		
class Santander < BrBoleto::Conta::Base
	# Código de Multa adotado pelo Santander
	def equivalent_codigo_multa
		#  Padrão    Código para    Descrição 
		{# da GEM     o Banco
			'1'    =>    '4',        # Com Multa
			'2'    =>    '4',        # Com Multa
			'3'    =>    '0',        # Sem Multa (Isento)
		}
		def default_codigo_multa
			'0'
		end
	end
end
```