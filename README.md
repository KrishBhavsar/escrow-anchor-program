# Anchor Escrow Program

A Solana smart contract built with [Anchor](https://www.anchor-lang.com/) that facilitates trustless token swaps between two parties using an escrow mechanism.

## Overview

The Anchor Escrow Program enables secure peer-to-peer token exchanges on Solana. One party (the "maker") deposits tokens and specifies how many tokens they wish to receive in return. Another party (the "taker") can then fulfill the swap by depositing the requested tokens, completing the exchange atomically.

## How It Works

### High-Level Flow

```
1. Maker initiates escrow (MAKE instruction)
   ├─ Deposits Token A into an escrow vault
   ├─ Specifies the amount of Token B they want
   └─ Creates an Escrow account with swap details

2. Taker fulfills the swap (TAKE instruction)
   ├─ Provides the requested Token B
   ├─ Receives Token A from the vault
   └─ Escrow transaction completes atomically

3. Fallback: Maker cancels (REFUND instruction)
   ├─ If no taker fulfills, maker can refund
   └─ Recovers Token A from the vault
```

## Instructions

### Make Instruction

Creates a new escrow swap offer.

**Parameters:**

- `seed`: A unique identifier (u64) to create multiple escrows per maker
- `receive`: The amount of Token B the maker wants to receive
- `amount`: The amount of Token A the maker is depositing

**Accounts Required:**

- `maker`: The party initiating the swap (must be signer & payer)
- `mint_a`: The mint of the token being deposited
- `mint_b`: The mint of the token being requested
- `maker_ata_a`: Maker's token account for Token A
- `vault`: Created ATA where Token A is deposited (controlled by escrow PDA)
- `token_program`: The SPL token program
- `associated_token_program`: For creating associated token accounts
- `system_program`: For account creation

**What Happens:**

1. Creates a PDA-based Escrow account
2. Creates an associated token account (vault) controlled by the Escrow PDA
3. Transfers Token A from maker to the vault

### Take Instruction

Fulfills the escrow by providing the requested tokens.

**Accounts Required:**

- `taker`: The party fulfilling the swap (must be signer)
- `maker`: The original escrow creator
- `mint_a` & `mint_b`: The token mints
- `taker_ata_b`: Taker's token account for Token B
- `maker_ata_a`: Maker's token account for Token A (receives refund)
- `vault`: The escrow's vault account (sends Token A)
- `escrow`: The Escrow state account
- `token_program`: The SPL token program
- `associated_token_program`: For account creation if needed
- `system_program`: For account creation if needed

**What Happens:**

1. Transfers Token B from taker to maker
2. Transfers Token A from vault to maker
3. Closes the escrow vault
4. Closes the Escrow account

### Refund Instruction

Allows the maker to cancel the escrow and recover their tokens.

**Accounts Required:**

- `maker`: The original escrow creator (must be signer)
- `mint_a`: The mint of the deposited token
- `maker_ata_a`: Maker's token account to receive refund
- `vault`: The escrow's vault account
- `escrow`: The Escrow state account
- `token_program`: The SPL token program
- `system_program`: For account cleanup

**What Happens:**

1. Transfers Token A from vault back to maker
2. Closes the vault and Escrow accounts

## Key Features

✨ **Atomic Swaps** - Both sides of the transaction happen together or not at all

🔐 **PDA-Based Security** - Uses Program Derived Addresses for secure token storage

🎯 **Multiple Escrows** - A single maker can create multiple independent escrows using different seeds

💰 **Token Agnostic** - Works with any SPL token (supports token extensions)

🧹 **Cleanup** - Completed/refunded escrows automatically close accounts and recover rent

## Project Structure

```
programs/anchor_escrow/
├── src/
│   ├── lib.rs              # Entry point & instruction routing
│   ├── state.rs            # Escrow account state definition
│   ├── errors.rs           # Custom error types
│   └── instructions/
│       ├── mod.rs
│       ├── make.rs         # Initiate escrow
│       ├── take.rs         # Fulfill escrow
│       └── refund.rs       # Cancel escrow
├── Cargo.toml
└── Xargo.toml
```

## Prerequisites

- [Rust](https://www.rust-lang.org/tools/install)
- [Solana CLI](https://docs.solana.com/cli/install-solana-cli-tools)
- [Anchor](https://www.anchor-lang.com/docs/installation)
- Node.js & npm/yarn (for testing)

## Building

```bash
# Build the program
anchor build

# The compiled program IDL will be in idls/anchor_escrow.json
```

## Deployment

### To Localnet

```bash
# Start a local Solana validator
solana-test-validator

# In another terminal, deploy
anchor deploy
```

### To Devnet

```bash
# Set cluster to devnet
solana config set --url devnet

# Deploy to devnet
anchor deploy --provider.cluster devnet
```

## Testing

```bash
# Run all tests
anchor test

# Run tests with specific cluster
yarn run ts-mocha -p ./tsconfig.json -t 1000000 tests/**/*.ts
```

Test file: `tests/anchor-litesvm-tests.rs`

## Security Considerations

⚠️ **Educational Code** - This is a learning project. Review thoroughly before production use.

- ✅ Uses PDA seeds with maker + seed for unique escrow identification
- ✅ Validates token mints match what was specified
- ✅ Uses checked token transfers to prevent overflow/underflow
- ✅ Proper account authority validation
- ✅ All accounts are validated and owned by correct programs

## Program ID

- **Mainnet/Devnet/Localnet**: `8F3byNyXVHzfmjKK9J2cxvVbKzRiVYh8icoprMUqSFmb`

## IDL

The Interface Definition Language file is generated at:

```
idls/anchor_escrow.json
```

This can be used by clients to interact with the program.

## Error Handling

The program includes custom error types in `errors.rs` for better error reporting and debugging.

## Example Usage

### Via Anchor CLI

```bash
# Make an escrow
anchor run make --args "seed:1 receive:1000000 amount:5000000"

# Take the escrow
anchor run take

# Refund the escrow (if not taken)
anchor run refund
```

### Via TypeScript/JavaScript Client

```typescript
import { Program, AnchorProvider } from '@coral-xyz/anchor';
import { PublicKey } from '@solana/web3.js';

// Load the program
const program = new Program(IDL, programId, provider);

// Create escrow
const tx = await program.methods
  .make(new anchor.BN(1), new anchor.BN(1000000), new anchor.BN(5000000))
  .accounts({
    maker: maker.publicKey,
    escrow: escrowPDA,
    mintA: mintAPubkey,
    mintB: mintBPubkey,
    makerAtaA: makerAtaA,
    vault: vaultPubkey,
    tokenProgram: TOKEN_PROGRAM_ID,
    associatedTokenProgram: ASSOCIATED_TOKEN_PROGRAM_ID,
    systemProgram: SystemProgram.programId,
  })
  .signers([maker])
  .rpc();
```

## Resources

- [Anchor Documentation](https://www.anchor-lang.com/docs/introduction)
- [Solana Documentation](https://docs.solana.com/)
- [SPL Token Program](https://spl.solana.com/token)
- [Escrow Pattern Overview](https://solanacookbook.com/)

## License

This project is provided as educational material. Use at your own discretion.

## Contributing

This is a learning project. Suggestions and improvements are welcome!
