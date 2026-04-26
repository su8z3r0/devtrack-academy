# Area 17: Prompt Engineering

## Obiettivi di Apprendimento

- Scrivere prompt efficaci
- Usare tecniche avanzate
- Implementare prompt templates
- Valutare qualità risposte

## Principi Fondamentali

### 1. Chiarezza e Specificità

```
❌ "Spiegami Docker"
✅ "Spiegami Docker Compose come se stessi insegnando a uno sviluppatore 
    junior che conosce già i container ma non l'orchestrazione. 
    Fornisci 3 esempi pratici di uso comune."
```

### 2. Struttura con Delimiter

```
Analizza il seguente codice PHP:

<code>
{{code}}
</code>

Focus su:
- Sicurezza
- Performance
- Leggibilità

Formato risposta:
1. Problemi trovati (se presenti)
2. Suggerimenti di refactoring
3. Esempio codice migliorato
```

### 3. Few-Shot Prompting

```
Classifica la difficoltà di questi esercizi:

Esempi:
Q: "Crea una funzione che somma due numeri"
A: "Facile"

Q: "Implementa un algoritmo di ordinamento quicksort"
A: "Medio"

Q: "{{user_question}}"
A:
```

## Tecniche Avanzate

### Chain of Thought

```
Rispondi alla domanda seguente mostrando il tuo ragionamento passo dopo passo.

Domanda: Un utente ha completato 3 lezioni su 10. 
Quante lezioni deve completare per raggiungere il 70%?

Ragionamento:
1. Calcola il 70% di 10: 0.7 * 10 = 7 lezioni
2. Sottrai le lezioni già completate: 7 - 3 = 4
3. Risposta: Deve completare 4 lezioni

Risposta: 4 lezioni
```

### Role Prompting

```
Sei un Senior DevOps Engineer con 10 anni di esperienza su AWS.
Devi revisionare la seguente infrastruttura Terraform:

<terraform>
{{code}}
</terraform>

Cerca problemi di:
- Sicurezza
- Costi
- Scalabilità
- Best practices AWS
```

### Self-Consistency

```
Genera 3 diverse implementazioni per questa feature, 
poi valuta quale è la migliore spiegando perché.

Feature: {{feature_description}}
```

## Templates nel Progetto

```php
class PromptTemplates
{
    public static function lessonExplanation(string $topic, string $level): string
    {
        return <<<PROMPT
Spiega il concetto di "{$topic}" per uno sviluppatore di livello {$level}.

Struttura:
1. Definizione concisa (2-3 frasi)
2. Perché è importante
3. Esempio pratico di codice
4. Errori comuni da evitare
5. Risorse per approfondire

Tono: professionale ma accessibile
Lunghezza: massimo 300 parole
PROMPT;
    }

    public static function codeReview(string $code, string $language): string
    {
        return <<<PROMPT
Revisiona il seguente codice {$language}:

```{$language}
{$code}
```

Criteri di valutazione:
- [ ] Correttezza funzionale
- [ ] Sicurezza
- [ ] Performance
- [ ] Leggibilità e manutenibilità
- [ ] Conformità agli standard PSR

Per ogni problema trovato, fornisci:
- Riga/i interessata/e
- Problema
- Suggerimento corretto
PROMPT;
    }
}
```

## Esercizi Pratici

1. **Prompt Base**: Scrivere prompt chiaro per spiegazione
2. **Few-Shot**: Addestrare con esempi
3. **Chain of Thought**: Ragionamento passo-passo
4. **System Prompt**: Configurare comportamento AI
5. **Evaluation**: Valutare e migliorare prompt

---

## Checklist Competenze

- [ ] Scrivere prompt chiari e specifici
- [ ] Usare delimiters per strutturare
- [ ] Implementare few-shot learning
- [ ] Usare chain of thought
- [ ] Creare template parametrizzati
- [ ] Valutare qualità risposte
- [ ] Ottimizzare prompt per task specifici
