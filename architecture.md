SIEM-Wazuh-Ubuntu-Win8/
├── manager-ubuntu/
│   ├── wazuh-manager.conf          ← Wazuh Manager config file
│   ├── rules/
│   │   ├── custom_rules.xml        ← Custom rules
│   │   └── decoders.xml            ← Custom decoders
│   └── scripts/
│       ├── install-manager.sh      ← Ubuntu install script
│       └── add-agent.sh            ← Agent registration script
├── agent-windows8/
│   ├── wazuh-agent.conf            ← Windows Agent config file
│   └── setup-guide.md              ← Manual setup instructions
