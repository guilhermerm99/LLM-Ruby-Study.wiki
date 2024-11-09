### **Parte 2: Pedra-Papel-Tesoura**

```markdown
# Parte 2: Pedra-Papel-Tesoura

## (a) Determinar Vencedor
Função que valida e identifica o vencedor entre dois jogadores.

```ruby
class WrongNumberOfPlayersError < StandardError; end
class NoSuchStrategyError < StandardError; end

def rps_game_winner(game)
    raise WrongNumberOfPlayersError unless game.length == 2
    valid_strategies = ['R', 'P', 'S']
    game.each { |player| raise NoSuchStrategyError unless valid_strategies.include?(player[1].upcase) }
    return game[0] if game[0][1] == game[1][1]

    winning_combinations = { 'R' => 'S', 'S' => 'P', 'P' => 'R' }
    winning_combinations[game[0][1].upcase] == game[1][1].upcase ? game[0] : game[1]
end
```

## (b) Torneio Pedra-Papel-Tesoura
Função recursiva para calcular o vencedor em um torneio.

```ruby
def rps_tournament_winner(tournament)
    return tournament if tournament[0].is_a?(String)
    rps_game_winner([rps_tournament_winner(tournament[0]), rps_tournament_winner(tournament[1])])
end
```

**Contribuição do LLM**: Sugestões para otimizar a lógica recursiva e antecipar erros como `WrongNumberOfPlayersError`.