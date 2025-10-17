# Risklens Documentation

This repository contains the official documentation for the Risklens API and platform.

## Built with Mintlify

This documentation is built using [Mintlify](https://mintlify.com), a modern documentation platform designed for beautiful, fast, and developer-friendly docs.

## Development

### Prerequisites

- Node.js 16+ and npm

### Local Development

1. Install the Mintlify CLI:

```bash
npm install -g @mintlify/cli
```

2. Run the development server:

```bash
mintlify dev
```

The documentation will be available at `http://localhost:3000`.

### Project Structure

```
risklens-docs/
├── mint.json              # Mintlify configuration
├── introduction.mdx       # Homepage
├── quickstart.mdx         # Getting started guide
├── authentication.mdx     # Authentication guide
├── essentials/            # Core concepts
│   ├── risk-scenarios.mdx
│   ├── loss-exceedance.mdx
│   └── monte-carlo-simulation.mdx
├── api-reference/         # API documentation
│   ├── introduction.mdx
│   ├── scenarios/
│   │   ├── create.mdx
│   │   ├── list.mdx
│   │   ├── get.mdx
│   │   ├── update.mdx
│   │   └── delete.mdx
│   └── analysis/
│       ├── run-simulation.mdx
│       └── get-results.mdx
└── guides/                # Step-by-step guides
    ├── getting-started.mdx
    ├── creating-scenarios.mdx
    ├── running-simulations.mdx
    └── interpreting-results.mdx
```

## Deployment

### Deploy to Mintlify

1. Sign up at [Mintlify](https://mintlify.com)
2. Connect this GitHub repository
3. Mintlify will automatically deploy on every push to `main`

### Deploy to Vercel (Alternative)

1. Install dependencies:

```bash
npm install
```

2. Deploy to Vercel:

```bash
npx vercel
```

## Contributing

1. Create a new branch for your changes
2. Make your edits to the MDX files
3. Test locally with `mintlify dev`
4. Submit a pull request

### Writing Guidelines

- Use clear, concise language
- Include code examples in multiple languages
- Add visual aids where helpful
- Keep examples up-to-date with the API

## Syncing with Main Repository

To keep API documentation in sync with the main Risklens repository:

1. API changes should include documentation updates
2. Use the same PR workflow for both code and docs
3. Reference the main repo commit in doc PRs

## Resources

- [Mintlify Documentation](https://mintlify.com/docs)
- [Risklens API](https://api.risklens.com)
- [Risklens Dashboard](https://app.risklens.com)

## License

MIT License - see LICENSE file for details
