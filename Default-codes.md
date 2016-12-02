### Códigos padrões adotados pela Gem

Como os bancos muitas vezes não seguem um padrão para os códigos utilizados na geração dos boletos, arquivos de remessa e retorno, então foi realizada uma padronização nos códigos dos bancos para facilitar no desenvolvimento e integração de novos bancos. A padronização foi realizada com base nos códigos da [FEBRABAN](https://github.com/Brunomm/br_boleto/tree/master/documentacoes_boletos/FEBRABAN) (Federação Brasileira de Bancos).

### Códigos que precisam ser alterados pelo bancos

Caso o banco não utilize algum dos padrões da gem, então ele deve sobreescrever o método do código desejado na conta (class BrBoleto::Conta) do banco.

Tomando como exemplo o código para Multa, que segundo o padrão da gem deve ser _1 = Valor fixo, 2 = Percentual, 3 = Isento_. Mas para o Banco Itaú o Código da Multa, que representa a isenção de juros e multa deve ser '0', diferentemente do padrão da gem que é '3'. Ou seja, se o código informado for '3', então a gem deve considerar '0'. Com isso, o código deve ser alterado para se adequar aos padrões do banco.

**Segue o exemplo que  demostra essa situação:**

```ruby		
# Configuração na Conta do Banco Itau
class Itau < BrBoleto::Conta::Base
	def equivalent_codigo_multa
		super.merge({ '3' => '0','0' => '0' }) # Isenção de juros e multa
	end
	def default_codigo_multa
		'0'
	end
end
```

Outro exemplo é do banco Santander que só trata o Código da Multa com os valores 4 ou 0, sendo _4 = Com Multa e 0 = Sem Multa (Isento)_. Então, nesse caso também é necessário alteração no código para seguir os padões do banco. 

**Veja o código abaixo que demostra esse caso:**

```ruby		
# Configuração na Conta do Banco Santander
class Santander < BrBoleto::Conta::Base
	def equivalent_codigo_multa
		#  Padrão    Código para    Descrição 
		{# da GEM     o Banco
			'1'    =>    '4',        # Com Multa
			'2'    =>    '4',        # Com Multa
			'3'    =>    '0',        # Sem Multa
		}
	end
	def default_codigo_multa
		'0'
	end
end
```