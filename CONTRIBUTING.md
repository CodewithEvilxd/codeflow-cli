# Contributing to CodeFlow CLI

First off, thank you for considering contributing to CodeFlow CLI! 🎉

It's people like you that make CodeFlow such a great tool for the developer community.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Pull Request Process](#pull-request-process)
- [Coding Guidelines](#coding-guidelines)
- [Commit Messages](#commit-messages)

## 📜 Code of Conduct

This project and everyone participating in it is governed by respect and professionalism. By participating, you are expected to uphold this code.

## 🤝 How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the existing issues to avoid duplicates. When you create a bug report, include as many details as possible:

- **Use a clear and descriptive title**
- **Describe the exact steps to reproduce the problem**
- **Provide specific examples** (code samples, command outputs, etc.)
- **Describe the behavior you observed** and what you expected
- **Include screenshots** if relevant
- **Environment details** (OS, Node.js version, etc.)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion:

- **Use a clear and descriptive title**
- **Provide a detailed description** of the suggested enhancement
- **Explain why this enhancement would be useful**
- **List examples** of how it would be used
- **Mention alternatives** you've considered

### Your First Code Contribution

Unsure where to begin? Look for issues labeled:
- `good first issue` - Simple issues for beginners
- `help wanted` - Issues that need assistance

## 🛠️ Development Setup

1. **Fork and clone the repository**
   ```bash
   git clone https://github.com/Codewithevilxd/codeflow-cli.git
   cd codeflow-cli
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   # Create a .env file
   echo "OPENAI_API_KEY=your_key_here" > .env
   # or
   echo "ANTHROPIC_API_KEY=your_key_here" > .env
   ```

4. **Run in development mode**
   ```bash
   npm run dev -- init
   npm run dev -- plan "test feature"
   ```

5. **Build the project**
   ```bash
   npm run build
   ```

6. **Run tests** (when implemented)
   ```bash
   npm test
   ```

## 🔄 Pull Request Process

1. **Create a feature branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```

2. **Make your changes**
   - Write clean, readable code
   - Follow the coding guidelines
   - Add comments where necessary
   - Update documentation if needed

3. **Test your changes**
   ```bash
   npm run build
   npm run type-check
   ```

4. **Commit your changes**
   ```bash
   git add .
   git commit -m "feat: add amazing feature"
   ```

5. **Push to your fork**
   ```bash
   git push origin feature/amazing-feature
   ```

6. **Open a Pull Request**
   - Provide a clear title and description
   - Reference any related issues
   - Include screenshots/examples if applicable
   - Wait for review and address feedback

## 📝 Coding Guidelines

### TypeScript Style

- Use TypeScript for all new code
- Define proper types, avoid `any` when possible
- Use meaningful variable and function names
- Keep functions small and focused
- Document complex logic with comments

### Code Structure

```typescript
// Good example
export async function generatePlan(description: string): Promise<Plan> {
  // Validate input
  if (!description) {
    throw new Error('Description is required');
  }

  // Main logic
  const plan = await createPlan(description);
  
  // Return result
  return plan;
}
```

### File Organization

- Keep related code together
- Use meaningful file and folder names
- Export only what's needed
- Import from specific paths

### Error Handling

```typescript
try {
  await riskyOperation();
} catch (error) {
  logger.error('Operation failed', error);
  throw new CodeFlowError('Specific error message', error);
}
```

## 💬 Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

### Examples

```bash
feat(plan): add interactive mode for plan generation
fix(verify): correct file path resolution issue
docs(readme): update installation instructions
refactor(core): simplify analyzer logic
```

## 🧪 Testing

When adding new features:

1. Write tests for your code
2. Ensure existing tests still pass
3. Test with both OpenAI and Anthropic APIs
4. Test on different operating systems if possible

## 📚 Documentation

- Update README.md if you change functionality
- Add JSDoc comments to new functions
- Update CHANGELOG.md with your changes
- Include examples in documentation

## 🎯 Areas for Contribution

We especially welcome contributions in these areas:

- **Testing**: Add unit and integration tests
- **Documentation**: Improve guides and examples
- **Features**: New export formats, AI providers
- **Bug Fixes**: Address open issues
- **Performance**: Optimize code analysis
- **UX**: Improve CLI interface and messages

## 📧 Questions?

If you have questions, feel free to:
- Open an issue for discussion
- Email: codewithevilxd@gmail.com
- Tag me on GitHub: @Codewithevilxd

## 🌟 Recognition

Contributors will be:
- Added to the README
- Mentioned in release notes
- Credited in relevant documentation

Thank you for contributing to CodeFlow! 🚀

---

**Made with ❤️ by Nishant Gaurav**
