# Powerhouse Security Agent

**Private template. First version, not fully tested.**

A calm security helper for small business owners, made for Claude. It looks, explains in plain words, and lets you choose. For adults (18+).

## What it does

- **Health check:** a look-only checkup of your computer, your backup and your AI assistant, with the top 3 things worth fixing
- **Who can do what:** one list of the people, apps and AI helpers with access
- **Before you install:** five questions about a new app, plugin or connector
- **Is this a scam?** the warning signs, and a safe way to find out
- **Something went wrong:** the first step now, then the rest in order

## Install

This is a private repository, so you need a GitHub account that has been invited. No GitHub account? Ask the person who shared this with you for the zip file, and use the upload choice on the Plugins screen if your version has one.

**Claude app:** open **Customize > Plugins**, select **Add > Add marketplace**, enter `mssheajohnson/powerhouse-security-agent`, then add the plugin. Menu words can change a little between versions.

**Claude Code:** run these two lines in the terminal, one at a time.

```
claude plugin marketplace add mssheajohnson/powerhouse-security-agent
claude plugin install powerhouse-security-agent@powerhouse-security-agent
```

Run the health check in **Claude Code** if you have it, because it can look at the computer itself. In the Claude app, your agent shows you where to look instead.

## Things to say

- "Run a health check."
- "Set up my security agent."
- "Is this email a scam?"
- "Is this safe to install?"
- "Who has access to what?"
- "I clicked a bad link."

## You decide

Every suggestion has choices, and "leave it as it is" is always one of them. It starts by asking before it changes a setting, installs or removes anything, sends or reports anything, or moves or deletes a file. You can change each of those. You type your own passwords.

## Privacy

Your rules, access list, log and reports live in your Documents folder, in Security Agent. Updates don't touch them, and the author never receives them. It has no scripts and adds no connections of its own.

## Good to know

Available for all operating systems. Tested on a Mac only. It can't promise that a computer or a message is safe, and it isn't legal advice.

## License

[MIT](LICENSE). Created by Shea Johnson. Independent; not affiliated with Anthropic.
