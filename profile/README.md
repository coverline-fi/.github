<a href="https://coverlinefi.xyz"><img src="coverline-landing.jpg" alt="Coverline: fully collateralized options on Stock Tokens, on Robinhood Chain (testnet)" width="100%"></a>

# Coverline

**Fully collateralized options on Stock Tokens, built on Robinhood Chain. Live on testnet.**

## Four moves
| Move | Strategy | You |
| --- | --- | --- |
| **Earn** | Covered call | hold the token and get a premium now; you may sell at the strike |
| **Buy the dip** | Cash-secured put | get a premium now; you may buy the token at the strike |
| **Protect** | Long put | pay a premium; you can sell at the strike if the price falls |
| **Upside** | Long call | pay a premium; you get the rise above the strike |

Before you sign, every order shows what you pay, what you receive, when, and the worst case.

## How it works
**Lock → Trade → Settle → Claim**
1. **Lock:** the writer locks 100% of the collateral in escrow (tokens for a call, cash for a put). No margin, no liquidation.
2. **Trade:** buyers fill orders in lots from an on-chain order book.
3. **Settle:** at expiry the series settles on a Chainlink price feed. If no report is close enough to expiry, settlement waits instead of using a stale price.
4. **Claim:** holders receive the payout and writers get back the rest of the collateral.

## Links
- Site: https://coverlinefi.xyz
- Testnet app: https://testnet.coverlinefi.xyz
- Docs: https://coverlinefi.xyz/docs
- Status: https://coverlinefi.xyz/status
- X: https://x.com/Coverlinefi_
- Showcase repo: https://github.com/coverline-fi/coverline

## Status
- **Testnet only** (Robinhood Chain testnet, chain 46630), with test assets that have no value.
- **External audit before mainnet.** There is no mainnet deployment.
- **No token.** Coverline has no token, no presale and no airdrop. Anyone offering a Coverline token is not us.

## For agents and developers
- **SDK** (TypeScript): typed reads and writes, and a preview of every order before it is signed. Docs: https://coverlinefi.xyz/docs/developers/sdk
- **MCP endpoint**: https://testnet-mcp.coverlinefi.xyz/mcp. AI clients read the market and get **unsigned** transactions with the full preview; it holds no keys and never sends. Docs: https://coverlinefi.xyz/docs/developers/mcp
- **Agents within limits:** an owner can let an agent trade within permissions, budgets and an expiry, enforced by the contract. Docs: https://coverlinefi.xyz/docs/developers/agents

## Issuer risk
Stock Tokens are tokenized debt securities, not shares. Their issuer can pause the token, block an address or burn tokens. If escrowed tokens are burned, payouts are pro rata. Read the risks: https://coverlinefi.xyz/docs/risks

## Availability
Not available in the US or to US persons, Canada, the United Kingdom or Switzerland, and not to investors in Cuba, Belarus, Iran, North Korea, Russia, Syria, Ukraine, South Sudan, Sudan, Myanmar or Venezuela. Further restrictions may apply. Nothing here is an offer or advice.

## Contact
- X: [@Coverlinefi_](https://x.com/Coverlinefi_)
- Reviewers: the source repositories are private. For read access, open an issue in [coverline-fi/coverline](https://github.com/coverline-fi/coverline/issues).
