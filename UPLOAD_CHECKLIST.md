# GitHub Profile README - Upload Checklist

## 📋 Pre-Upload Checklist

### 1. Repository Setup
- [ ] Create a new repository on GitHub: `kumkumjangir/kumkumjangir`
  - Repository name must exactly match the username: `kumkumjangir`
  - Make it public
  - Initialize with a README (we'll replace it)
- [ ] Navigate to the new repository

### 2. Upload Project Files
- [ ] Upload all files:
  - `README.md` → Repository root
  - `.github/workflows/main.yml` → `.github/workflows/`
  - `.github/workflows/gitascii.yml` → `.github/workflows/`
  - `gitascii_test.json` → Repository root (or keep in .github if preferred)
- [ ] Ensure the folder structure matches the expected layout

### 3. GitHub Actions Workflows
- [ ] Go to the **Actions** tab in your new repository
- [ ] **Workflow 1: main.yml** - "Generate Profile Datas"
  - This workflow runs every 12 hours
  - Generates the contribution snake animation
  - Publishes SVG assets to the `output` branch
  - Click "Run workflow" to trigger the initial run
- [ ] **Workflow 2: gitascii.yml** - "Update GitAscii"
  - This workflow runs every hour (at :26 minutes)
  - Generates and publishes GitAscii SVG widgets
  - Uses the `GitAscii/action@main` action

### 4. Verification Steps
- [ ] **Wait 5-10 minutes** after the first workflow run
- [ ] Check that the GitHub profile README displays correctly at `https://github.com/kumkumjangir`
- [ ] Verify the animated typing role appears with multiple roles
- [ ] Confirm GitHub Stats, Streak, and Contribution Graph are visible
- [ ] Check the contribution snake animation renders
- [ ] Verify GitAscii widgets display with the modern-dev theme
- [ ] Confirm all project links redirect to actual repositories
- [ ] Test on both desktop and mobile views

### 5. Custom SVG Assets (Optional)
- [ ] If you want custom banners, create SVGs and host them
- [ ] Update the `<picture>` tag in README.md with your custom banner URLs
- [ ] Re-run the workflows to regenerate assets

### 6. Troubleshooting
| Issue | Solution |
|-------|----------|
| Badges not loading | Verify raw GitHub URL accessibility |
| Actions not triggering | Check workflow runs in the Actions tab |
| Contribution graph empty | Ensure the github-script step has proper API access |
| GitAscii widgets missing | Check GitAscii action configuration |
| Typing animation not working | Verify DOMContentLoaded event fires |

### 7. Final Confirmation
- [ ] Profile README displays all sections correctly
- [ ] All SVG widgets load without errors
- [ ] GitHub Actions workflows are active and running
- [ ] No broken image URLs or 404 errors
- [ ] Profile looks professional on all screen sizes

---

## 🚀 How to Upload

```bash
# 1. Create the repository on GitHub.com
#    Go to https://github.com/new and create: kumkumjangir/kumkumjangir

# 2. Upload files via GitHub UI or Git

# Option A: GitHub UI
# 1. Go to your new repo: https://github.com/kumkumjangir/kumkumjangir
# 2. Click "Add file" → "Upload files"
# 3. Drag and drop all 4 project files
# 4. Commit changes

# Option B: Git CLI
git clone https://github.com/kumkumjangir/kumkumjangir.git
cd kumkumjangir
cp ./template/* .  # Copy all files from the extracted project folder
git add .
git commit -m "Customize profile for kumkumjangir"
git push origin main

# 3. Go to the Actions tab and trigger the workflows manually
#    or wait for the scheduled runs
```

## 📊 Expected Final Profile Layout

1. **Welcome banner** with animated typing role (Software Developer → AI Enthusiast → Full Stack Engineer → Problem Solver → Startup Builder)
2. **About Me** section with developer introduction
3. **Featured Projects** grid with actual repository links
4. **GitHub Statistics** (stats, top languages, streak)
5. **Contribution Activity** graph and snake animation
6. **Technology Stack** organized by category
7. **Contact links** (GitHub, LinkedIn, Email, Twitter)
8. **Professional footer**

## 🛠️ Workflow Management

### main.yml Workflow
- **Triggers**: Every 12 hours + manual dispatch
- **Jobs**: 
  - Snake animation generation (Platane/snk)
  - Contribution graph generation
  - Publish to `output` branch

### gitascii.yml Workflow  
- **Triggers**: Every hour (at :26 minute) + manual dispatch
- **Jobs**:
  - GitAscii SVG generation and publication
  - Uses `GitAscii/action@main`
  - Configuration: username=kumkumjangir, modern theme

### Output Branch
- Both workflows publish to the `output` branch
- Contains generated SVG files
- GitHub Pages serves these assets to the profile