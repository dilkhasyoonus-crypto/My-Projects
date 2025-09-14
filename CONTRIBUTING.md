# Contributing to Business Idea Generator

Thank you for your interest in contributing to the Business Idea Generator! We welcome contributions from the community and are grateful for your support.

## 🤝 How to Contribute

### Reporting Issues

If you find a bug or have a suggestion for improvement:

1. **Check existing issues** to avoid duplicates
2. **Create a new issue** with a clear title and description
3. **Include steps to reproduce** the issue (if applicable)
4. **Add screenshots** if they help explain the problem

### Suggesting New Features

We're always looking for ways to improve the tool:

1. **Open a feature request** issue
2. **Describe the feature** and its benefits
3. **Explain the use case** and target users
4. **Consider implementation complexity**

### Adding New Business Ideas

To add new business ideas to the database:

1. Follow the `BusinessIdea` interface structure in `src/types/business.ts`
2. Include realistic financial data for the Indian market
3. Provide comprehensive resource lists
4. Add detailed pros and cons
5. Ensure all required fields are filled

#### Business Idea Template

```typescript
{
  id: 'unique-id',
  title: 'Business Name',
  description: 'Detailed description of the business opportunity',
  category: 'Industry Category',
  initialInvestment: { min: 100000, max: 500000 },
  monthlyExpenses: 50000,
  potentialRevenue: {
    monthly: { min: 80000, max: 200000 },
    yearly: { min: 960000, max: 2400000 }
  },
  resources: [
    {
      category: 'Equipment',
      items: ['Item 1', 'Item 2', 'Item 3']
    }
    // ... more resource categories
  ],
  timeToBreakeven: '6-12 months',
  riskLevel: 'Medium',
  marketPotential: 'Large',
  skillsRequired: ['Skill 1', 'Skill 2'],
  timeline: '2-3 months to launch',
  pros: ['Advantage 1', 'Advantage 2'],
  cons: ['Challenge 1', 'Challenge 2'],
  targetAudience: 'Description of target customers'
}
```

## 🛠️ Development Setup

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/yourusername/business-idea-generator.git
   cd business-idea-generator
   ```

3. **Install dependencies**:
   ```bash
   npm install
   ```

4. **Create a new branch** for your feature:
   ```bash
   git checkout -b feature/your-feature-name
   ```

5. **Start the development server**:
   ```bash
   npm run dev
   ```

## 📝 Code Style Guidelines

### TypeScript/React

- Use **TypeScript** for all new code
- Follow **React functional components** with hooks
- Use **proper type definitions** for all props and state
- Implement **error boundaries** where appropriate

### Styling

- Use **Tailwind CSS** classes for styling
- Follow **responsive design** principles
- Maintain **consistent spacing** using Tailwind's spacing scale
- Use **semantic color names** from the design system

### File Organization

- Keep components in `src/components/`
- Store types in `src/types/`
- Place data files in `src/data/`
- Use **descriptive file names**
- Follow **single responsibility principle**

### Naming Conventions

- **Components**: PascalCase (e.g., `BusinessCard.tsx`)
- **Files**: camelCase for utilities, PascalCase for components
- **Variables**: camelCase
- **Constants**: UPPER_SNAKE_CASE
- **Types/Interfaces**: PascalCase

## 🧪 Testing

Before submitting your contribution:

1. **Test your changes** thoroughly
2. **Check responsive design** on different screen sizes
3. **Verify accessibility** features work correctly
4. **Ensure no console errors** in development mode

## 📋 Pull Request Process

1. **Update documentation** if needed
2. **Add/update tests** for new functionality
3. **Ensure your code follows** the style guidelines
4. **Write a clear PR description** explaining your changes
5. **Link related issues** in your PR description

### PR Description Template

```markdown
## Description
Brief description of changes made.

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Performance improvement
- [ ] Code refactoring

## Testing
- [ ] Tested on desktop
- [ ] Tested on mobile
- [ ] Tested with different user preferences
- [ ] No console errors

## Screenshots (if applicable)
Add screenshots to help explain your changes.

## Related Issues
Closes #issue_number
```

## 🎯 Areas for Contribution

We especially welcome contributions in these areas:

### High Priority
- **New business ideas** with accurate Indian market data
- **Mobile responsiveness** improvements
- **Accessibility** enhancements
- **Performance optimizations**

### Medium Priority
- **UI/UX improvements**
- **Additional filtering options**
- **Better error handling**
- **Code documentation**

### Future Features
- **User authentication**
- **Business plan generator**
- **Market trend integration**
- **Funding opportunity recommendations**

## 🏆 Recognition

Contributors will be recognized in:
- **README.md** acknowledgments section
- **GitHub contributors** list
- **Release notes** for significant contributions

## 📞 Getting Help

If you need help with contributing:

1. **Check existing documentation**
2. **Look at similar implementations** in the codebase
3. **Ask questions** in GitHub issues
4. **Join our community discussions**

## 📜 Code of Conduct

By participating in this project, you agree to abide by our Code of Conduct:

- **Be respectful** and inclusive
- **Provide constructive feedback**
- **Focus on the project goals**
- **Help create a welcoming environment**

Thank you for contributing to the Business Idea Generator! 🚀