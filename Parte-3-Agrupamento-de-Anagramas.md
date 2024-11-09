### **Parte 3: Agrupamento de Anagramas**

```markdown
# Parte 3: Agrupamento de Anagramas

Função que agrupa palavras anagramas em listas.

```ruby
def combine_anagrams(words)
    words.group_by { |word| word.downcase.chars.sort.join }.values
end
```

**Contribuição do LLM**: Sugestões para identificar anagramas e melhorar a eficiência da função.