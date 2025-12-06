# Contributing to Terraform AWS Documentation Toolkit

Thank you for your interest in contributing!

## How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Add tests if applicable
5. Commit your changes (`git commit -m 'Add amazing feature'`)
6. Push to the branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

## Development Setup

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/terraform-docs-toolkit.git
cd terraform-docs-toolkit

# Install dependencies
pip3 install -r requirements.txt

# Run tests
python3 -m pytest tests/
```

## Code Style

- Follow PEP 8 for Python code
- Use meaningful variable names
- Add docstrings to functions
- Keep functions focused and small

## Testing

Please add tests for new features:

```python
# tests/test_feature.py
def test_new_feature():
    # Your test here
    pass
```

## Documentation

Update README.md if you:
- Add new features
- Change configuration options
- Modify installation steps

## Questions?

Open an issue or start a discussion!
