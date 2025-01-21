# Git Flow Quick Reference Guide

## Initialize Git Flow in Your Repository

```bash
git flow init
```

* Accept the default branch names (`main` and `develop`) and prefixes.

## Starting a Feature

```bash
git flow feature start feature-name
```

## Finishing a Feature

```bash
git flow feature finish feature-name
```

* This merges the feature back into `develop` and deletes the feature branch.

## Starting a Release

```bash
git flow release start release-version
```

## Finishing a Release

```bash
git flow release finish release-version
```

* This merges the release into `main` and `develop`, tags the release, and deletes the release branch.

## Starting a Hotfix

```bash
git flow hotfix start hotfix-name
```

## Finishing a Hotfix

```bash
git flow hotfix finish hotfix-name
```

* This merges the hotfix into `main` and `develop`, tags the hotfix, and deletes the hotfix branch.

**Note**: While Git Flow provides command-line tools, you can also perform these actions using standard Git commands as outlined in the **Development Workflow** section.