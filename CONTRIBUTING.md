# Proposing a change

The list records words that instruments already use when they class an x402 call and publish the result. A change is proposed in an issue first, and goes in when both maintainers agree.

## Before you open an issue

- Read the current version in [VOCABULARY.md](VOCABULARY.md) and the [changes](CHANGELOG.md). Many proposals are already covered under another name.
- The list holds terms, principles and failure modes only. It holds no figures, no data about any seller, and no rules for how a buyer or seller should behave.

## What an issue needs

1. **The change**: the exact wording you propose, and where it goes (a term, a principle, or a failure mode under a stage).
2. **The stage it maps to**, using the existing stages and failure modes. A new failure mode needs a case that none of the existing ones covers.
3. **The instrument that uses it today**: an instrument that classes calls and publishes results with this word or this distinction, with a link to where it publishes them.
4. **Words already in the list**: a proposal uses defined terms. A new term comes with its definition.
5. **No outside references to open drafts**: the list cites only published, versioned texts.

The [change proposal](https://github.com/machine-commerce-terms/x402-vocabulary/issues/new?template=change-proposal.yml) form asks for each of these.

## What happens next

- Both maintainers read the issue and answer in it. An agreed change gets a pull request that links the issue.
- A pull request without an agreed issue is closed with a pointer to this file. Typos and broken links are the exception.
- Changes are released in numbered versions with a line in the changelog. A failure mode keeps its number. A released version is never edited.
- Where the maintainers define a term differently, both definitions are shown under "Defined differently".

## Using the list

Anyone who measures x402 calls may use the list and publish counts against it, citing the version used. No issue is needed for that. Licence: [CC-BY 4.0](LICENSE).
