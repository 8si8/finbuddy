import { useStore } from '@/store'
import { Card, Button, Select, Toggle } from '@/components/shared/ui'
import { CURRENCY_OPTIONS } from '@/data/defaults'
import { generateDemoData } from '@/data/sampleData'
import { storage } from '@/lib/storage'

export function SettingsPage() {
  const { settings, updateSettings, clearAllData, loadDemoData, transactions, isDemoData } = useStore()

  const handleCurrency = (code: string) => {
    const opt = CURRENCY_OPTIONS.find(c => c.code === code)
    if (opt) updateSettings({ currency: opt.code, currencySymbol: opt.symbol })
  }

  const handleExportAll = () => {
    const data = {
      transactions: storage.getTransactions(),
      accounts: storage.getAccounts(),
      categories: storage.getCategories(),
      rules: storage.getRules(),
      goals: storage.getGoals(),
      settings: storage.getSettings(),
      exportedAt: new Date().toISOString(),
    }
    const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' })
    const url = URL.createObjectURL(blob)
    const a = document.createElement('a')
    a.href = url
    a.download = `finflow_backup_${new Date().toISOString().slice(0, 10)}.json`
    a.click()
    URL.revokeObjectURL(url)
  }

  const handleImportBackup = () => {
    const input = document.createElement('input')
    input.type = 'file'
    input.accept = '.json'
    input.onchange = async (e) => {
      const file = (e.target as HTMLInputElement).files?.[0]
      if (!file) return
      try {
        const text = await file.text()
        const data = JSON.parse(text)
        if (data.transactions) storage.saveTransactions(data.transactions)
        if (data.accounts) storage.saveAccounts(data.accounts)
        if (data.categories) storage.saveCategories(data.categories)
        if (data.rules) storage.saveRules(data.rules)
        if (data.goals) storage.saveGoals(data.goals)
        if (data.settings) storage.saveSettings(data.settings)
        window.location.reload()
      } catch {
        alert('Failed to import backup. Please check the file format.')
      }
    }
    input.click()
  }

  return (
    <div className="space-y-6 animate-fade-in max-w-2xl">
      <h1 className="font-display font-bold text-xl text-text-primary">Settings</h1>

      {/* Preferences */}
      <Card>
        <h2 className="font-display font-semibold text-text-primary mb-4">Preferences</h2>
        <div className="space-y-4">
          <Select
            label="Currency"
            value={settings.currency}
            options={CURRENCY_OPTIONS.map(c => ({ value: c.code, label: `${c.symbol} ${c.name} (${c.code})` }))}
            onChange={e => handleCurrency(e.target.value)}
          />
          <Select
            label="Date format"
            value={settings.dateFormat}
            options={[
              { value: 'dd/MM/yyyy', label: 'DD/MM/YYYY (UK)' },
              { value: 'MM/dd/yyyy', label: 'MM/DD/YYYY (US)' },
              { value: 'yyyy-MM-dd', label: 'YYYY-MM-DD (ISO)' },
            ]}
            onChange={e => updateSettings({ dateFormat: e.target.value })}
          />
          <Toggle
            checked={settings.defaultExcludeTransfers}
            onChange={v => updateSettings({ defaultExcludeTransfers: v })}
            label="Exclude transfers from spending analysis by default"
          />
        </div>
      </Card>

      {/* Storage */}
      <Card>
        <h2 className="font-display font-semibold text-text-primary mb-4">Local Storage</h2>
        <div className="space-y-3">
          <div className="flex items-center justify-between p-3 bg-surface-2 rounded-xl">
            <span className="text-sm font-body text-text-secondary">Data stored locally</span>
            <span className="font-mono text-xs text-accent-green">{storage.estimateSize()}</span>
          </div>
          <div className="flex items-center justify-between p-3 bg-surface-2 rounded-xl">
            <span className="text-sm font-body text-text-secondary">Total transactions</span>
            <span className="font-mono text-xs text-text-primary">{transactions.length}</span>
          </div>
          <p className="text-xs text-text-muted font-body">
            All your data is stored exclusively in your browser's localStorage. Nothing is sent to any server.
            Data persists between sessions but will be lost if you clear your browser data.
          </p>
        </div>
      </Card>

      {/* Backup */}
      <Card>
        <h2 className="font-display font-semibold text-text-primary mb-4">Backup & Restore</h2>
        <div className="space-y-3">
          <div className="flex gap-3">
            <Button variant="secondary" onClick={handleExportAll}>
              ↓ Export backup (JSON)
            </Button>
            <Button variant="secondary" onClick={handleImportBackup}>
              ↑ Import backup
            </Button>
          </div>
          <p className="text-xs text-text-muted font-body">
            Export a full JSON backup of all your transactions, categories, rules, and goals. Import it to restore on another device or after clearing browser data.
          </p>
        </div>
      </Card>

      {/* Demo / Reset */}
      <Card>
        <h2 className="font-display font-semibold text-text-primary mb-4">Data Management</h2>
        <div className="space-y-3">
          {!isDemoData && transactions.length === 0 && (
            <Button variant="secondary" onClick={() => loadDemoData(generateDemoData())}>
              Load demo data
            </Button>
          )}
          <Button
            variant="danger"
            onClick={() => {
              if (confirm('This will permanently delete ALL your transactions, goals, and custom categories. Are you sure?')) {
                clearAllData()
              }
            }}
          >
            ⚠ Clear all data
          </Button>
          <p className="text-xs text-text-muted font-body">
            Clearing data is irreversible. Export a backup first if you want to keep your data.
          </p>
        </div>
      </Card>

      {/* About */}
      <Card>
        <h2 className="font-display font-semibold text-text-primary mb-3">About FinFlow</h2>
        <div className="space-y-1 text-xs font-body text-text-muted">
          <p>Version 1.0.0</p>
          <p>Built with React + TypeScript + Vite + Recharts + Zustand</p>
          <p>100% client-side. No server. No tracking. No accounts required.</p>
          <p className="mt-3">
            <a href="https://github.com" target="_blank" rel="noopener noreferrer" className="text-accent-blue hover:underline">
              GitHub Repository →
            </a>
          </p>
        </div>
      </Card>
    </div>
  )
}
