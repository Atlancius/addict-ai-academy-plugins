# Exemples de cycle par runner

## Table des matières
- Node test
- Rust

## Node test

```ts
import assert from 'node:assert/strict';
import { describe, it } from 'node:test';
import { calculateTotal } from './cart.ts';

describe('calculateTotal', () => {
	it('returns 0 for an empty cart', () => {
		assert.equal(calculateTotal([]), 0);
	});
	it.todo('applies a percentage discount');
});
```

Erreur attendue : assertion directe, pas de `try`/`catch`.

```ts
it('rejects invalid config', async () => {
	await assert.rejects(loadConfig('bad.json'), Error);
});
```

## Rust

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    #[ignore]
    fn applies_percentage_discount() { todo!() }

    #[test]
    fn returns_zero_for_empty_cart() { assert_eq!(calculate_total(&[]), 0); }

    #[test]
    fn parses_valid_input() -> Result<(), Box<dyn std::error::Error>> {
        assert_eq!(parse("42")?, 42);
        Ok(())
    }
}
```

`cargo test -- --ignored` lance les tests ignorés ; `-- --nocapture` montre stdout. Préférer un test qui retourne `Result` à `#[should_panic]` pour les erreurs récupérables.
