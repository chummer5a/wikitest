# Chummer5a Wiki Test Repository

This repository demonstrates how to use GitHub Actions to automatically sync content to a GitHub wiki using the [GitHub Wiki Action](https://github.com/marketplace/actions/github-wiki-action).

## Overview

This setup uses the [Andrew-Chen-Wang/github-wiki-action](https://github.com/marketplace/actions/github-wiki-action) to automatically publish content from the `wiki/` directory to the repository's GitHub wiki.

## Features

- **Automatic Wiki Sync**: Content in the `wiki/` directory is automatically published to the GitHub wiki
- **Multiple Triggers**: Runs on push to main branch, manual dispatch, and daily schedule
- **Concurrency Control**: Prevents multiple wiki updates from running simultaneously
- **Preprocessing**: Automatically handles README.md → Home.md conversion and link formatting

## Setup Instructions

### 1. Initial Wiki Setup

**Important**: You must manually create the first wiki page before the action can work:

1. Go to your repository's Wiki tab
2. Click "Create the first page" 
3. Add any content and save
4. This creates the `.wiki.git` repository that the action needs

### 2. Workflow Configuration

The workflow is configured in `.github/workflows/sync-wiki.yml` and includes:

- **Triggers**: Push to main, manual dispatch, daily schedule
- **Permissions**: `contents: write` for wiki access
- **Concurrency**: Prevents overlapping runs
- **Preprocessing**: Handles markdown formatting for GitHub wikis

### 3. Content Structure

Place your wiki content in the `wiki/` directory:

```
wiki/
├── index.md          # Main wiki page (becomes Home.md)
├── installation.md   # Installation guide
├── user-guide.md     # User documentation
├── troubleshooting.md # Troubleshooting guide
└── api.md           # API documentation
```

### 4. File Naming

- **Home.md**: The main wiki page (created from `index.md` or `README.md`)
- **Other files**: Use descriptive names with hyphens (e.g., `user-guide.md`)
- **Links**: Use relative paths between markdown files

## Usage

### Adding New Content

1. Create new `.md` files in the `wiki/` directory
2. Commit and push to the main branch
3. The workflow will automatically publish to the wiki

### Updating Existing Content

1. Edit existing `.md` files in the `wiki/` directory
2. Commit and push changes
3. The workflow will update the corresponding wiki pages

### Manual Trigger

You can manually trigger the workflow:

1. Go to the Actions tab in your repository
2. Select "Publish Wiki" workflow
3. Click "Run workflow"
4. Choose the branch and click "Run workflow"

## Workflow Features

### Automatic Triggers

- **Push to main**: Updates wiki when content changes
- **Daily schedule**: Runs at 2 AM UTC to sync any missed updates
- **Manual dispatch**: Allows manual triggering for testing

### Content Processing

- **README.md → Home.md**: Automatically converts README to wiki homepage
- **Link formatting**: Converts relative links to work in both source and wiki
- **Empty commit prevention**: Skips updates when no changes are detected

### Cross-Repository Support

To sync content from this repository to another repository's wiki:

1. Create a Personal Access Token with wiki write permissions
2. Add the token as a repository secret
3. Configure the workflow with:
   ```yaml
   with:
     token: ${{ secrets.WIKI_TOKEN }}
     repository: target-org/target-repo
   ```

## Sample Content

This repository includes sample wiki content for Chummer5a, a Shadowrun character creation tool:

- **Installation Guide**: Step-by-step installation instructions
- **User Guide**: Comprehensive user documentation
- **Troubleshooting**: Common issues and solutions
- **API Documentation**: Developer resources

## Troubleshooting

### Common Issues

1. **Wiki not updating**: Ensure you've created the first wiki page manually
2. **Permission errors**: Check that the workflow has `contents: write` permission
3. **File not found**: Verify files are in the `wiki/` directory
4. **Links broken**: Use relative paths between markdown files

### Debug Mode

Enable debug mode by setting `dry-run: true` in the workflow to see what would be published without actually updating the wiki.

## Resources

- [GitHub Wiki Action Documentation](https://github.com/marketplace/actions/github-wiki-action)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Markdown Guide](https://www.markdownguide.org/)
- [Chummer5a Repository](https://github.com/chummer5a/chummer5a)

## License

This repository is for testing purposes. The sample content is based on Chummer5a documentation.
