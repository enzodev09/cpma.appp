<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#000000">
    
    <!-- Ícone e Configuração PWA -->
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <link rel="apple-touch-icon" href="https://cdn-icons-png.flaticon.com/512/3097/3097180.png">
    <link rel="icon" type="image/png" href="https://cdn-icons-png.flaticon.com/512/3097/3097180.png">

    <title>CPMA Driver V3</title>
    
    <!-- Bibliotecas Necessárias -->
    <script src="https://unpkg.com/react@18/umd/react.production.min.js" crossorigin></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js" crossorigin></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Correção para Gráficos -->
    <script src="https://unpkg.com/prop-types/prop-types.min.js"></script>
    <script src="https://unpkg.com/recharts@2.10.0/umd/Recharts.js"></script>

    <style>
        body { background-color: #09090b; color: white; -webkit-tap-highlight-color: transparent; font-family: sans-serif; }
        .glass { background: rgba(24, 24, 27, 0.6); backdrop-filter: blur(8px); border: 1px solid rgba(255,255,255,0.1); }
        button:active { transform: scale(0.96); }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect } = React;
        const { AreaChart, Area, ResponsiveContainer } = Recharts;

        // Ícones
        const Icons = {
            Car: () => <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M19 17h2c.6 0 1-.4 1-1v-3c0-.9-.7-1.7-1.5-1.9C18.7 10.6 16 10 16 10s-1.3-1.4-2.2-2.3c-.5-.4-1.1-.7-1.8-.7H5c-.6 0-1.1.4-1.4.9l-1.4 2.9A3.7 3.7 0 0 0 2 12v4c0 .6.4 1 1 1h2"/><circle cx="7" cy="17" r="2"/><circle cx="17" cy="17" r="2"/><path d="M14 17h-6"/></svg>,
            Wallet: () => <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M19 7V4a1 1 0 0 0-1-1H5a2 2 0 0 0 0 4h15a1 1 0 0 1 1 1v4h-3a2 2 0 0 0 0 4h3a1 1 0 0 0 1-1v-2a1 1 0 0 0-1-1"/><path d="M3 5v14a2 2 0 0 0 2 2h15a1 1 0 0 0 1-1v-4"/></svg>,
            Gas: () => <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M3 22v-8a2 2 0 0 1 2-2h6a2 2 0 0 1 2 2v8"/><path d="M15 9h.01"/><path d="M12 2v6"/><path d="M12 5h7a2 2 0 0 1 2 2v4a2 2 0 0 1-2 2h-2"/></svg>,
            Trash: () => <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M3 6h18"/><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"/><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"/></svg>,
            Alert: () => <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#ef4444" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="m21.73 18-8-14a2 2 0 0 0-3.48 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.73-3Z"/><line x1="12" x2="12" y1="9" y2="13"/><line x1="12" x2="12.01" y1="17" y2="17"/></svg>,
            Plus: () => <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="3" strokeLinecap="round" strokeLinejoin="round"><path d="M5 12h14"/><path d="M12 5v14"/></svg>,
            Minus: () => <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="3" strokeLinecap="round" strokeLinejoin="round"><path d="M5 12h14"/></svg>
        };

        const App = () => {
            // BANCO DE DADOS LOCAL (Local Storage)
            const [transactions, setTransactions] = useState(() => {
                const saved = localStorage.getItem('cpma_db_v3');
                return saved ? JSON.parse(saved) : [];
            });
            
            const [viewMode, setViewMode] = useState('daily');
            const [showModal, setShowModal] = useState(false);
            const [transType, setTransType] = useState('income');
            const [amountStr, setAmountStr] = useState('');
            const [category, setCategory] = useState('');
            
            // CONFIGURAÇÃO FINANCEIRA
            const RENT_MONTHLY = 3600;
            const RENT_DAILY = RENT_MONTHLY / 30; // R$ 120,00

            // Salva no banco de dados toda vez que muda algo
            useEffect(() => {
                localStorage.setItem('cpma_db_v3', JSON.stringify(transactions));
            }, [transactions]);

            // Lógica de Datas
            const today = new Date();
            const getFilteredData = () => {
                const startOfDay = new Date(today); startOfDay.setHours(0,0,0,0);
                const endOfDay = new Date(today); endOfDay.setHours(23,59,59,999);
                const startOfMonth = new Date(today.getFullYear(), today.getMonth(), 1);
                const endOfMonth = new Date(today.getFullYear(), today.getMonth() + 1, 0);

                return transactions.filter(t => {
                    const tDate = new Date(t.date);
                    return viewMode === 'daily' 
                        ? (tDate >= startOfDay && tDate <= endOfDay)
                        : (tDate >= startOfMonth && tDate <= endOfMonth);
                });
            };

            const filtered = getFilteredData();
            
            const income = filtered.filter(t => t.type === 'income').reduce((acc, t) => acc + t.amount, 0);
            const variableExp = filtered.filter(t => t.type === 'expense').reduce((acc, t) => acc + t.amount, 0);

            // Cálculo Inteligente do Aluguel
            let fixedCost = 0;
            if (viewMode === 'daily') {
                fixedCost = RENT_DAILY; // R$ 120 hoje
            } else {
                // Se for mensal, calcula R$ 120 x Dias Passados no mês
                const daysPassed = today.getDate();
                fixedCost = daysPassed * RENT_DAILY;
            }

            const totalExp = variableExp + fixedCost;
            const balance = income - totalExp;
            
            // Formatador de Dinheiro
            const formatMoney = (val) => val.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });

            // Adicionar Transação
            const handleAdd = () => {
                if (!amountStr || !category) return;
                const val = parseFloat(amountStr.replace(',', '.'));
                setTransactions([{
                    id: Date.now(), amount: val, type: transType, category, date: new Date().toISOString()
                }, ...transactions]);
                setShowModal(false); setAmountStr(''); setCategory('');
            };

            const handleDelete = (id) => {
                if(confirm("Apagar este registro?")) setTransactions(transactions.filter(t => t.id !== id));
            };

            const cats = {
                income: [
                    {id:'uber', label:'Uber', icon: <Icons.Car/>},
                    {id:'99', label:'99 Pop', icon: <Icons.Car/>},
                    {id:'ind', label:'InDrive', icon: <Icons.Car/>},
                    {id:'tip', label:'Gorjeta', icon: <Icons.Wallet/>}
                ],
                expense: [
                    {id:'gas', label:'Gasolina', icon: <Icons.Gas/>},
                    {id:'food', label:'Alimentação', icon: <Icons.Car/>},
                    {id:'multa', label:'MULTA', icon: <Icons.Alert/>}
                    // Manutenção removida conforme pedido
                ]
            };

            // Dados simples para o gráfico de área
            const chartData = [
              { name: 'Início', val: 0 },
              { name: 'Atual', val: balance }
            ];

            return (
                <div className="min-h-screen pb-24 font-sans select-none">
                    {/* Header */}
                    <div className="sticky top-0 bg-[#09090b]/95 backdrop-blur z-20 border-b border-zinc-800 pb-2">
                        <div className="px-5 pt-12 pb-2 flex justify-between items-center">
                            <h1 className="text-2xl font-black tracking-tight">CPMA <span className="text-orange-500">DRIVER</span></h1>
                            <span className="text-[10px] text-zinc-600 border border-zinc-800 px-2 rounded-full">ALUGUEL: R$ 3.600</span>
                        </div>
                        
                        {/* Seletor Diário/Mensal */}
                        <div className="px-5 mt-2">
                            <div className="bg-zinc-900 p-1 rounded-xl flex border border-zinc-800 relative">
                                <button onClick={()=>setViewMode('daily')} className={`relative z-10 flex-1 py-2 rounded-lg text-sm font-bold transition-all duration-300 ${viewMode ==='daily' ? 'text-white' : 'text-zinc-500'}`}>DIÁRIO</button>
                                <button onClick={()=>setViewMode('monthly')} className={`relative z-10 flex-1 py-2 rounded-lg text-sm font-bold transition-all duration-300 ${viewMode ==='monthly' ? 'text-white' : 'text-zinc-500'}`}>MENSAL</button>
                                
                                {/* Fundo animado do botão */}
                                <div className={`absolute top-1 bottom-1 w-[48%] rounded-lg transition-all duration-300 ${viewMode === 'daily' ? 'left-1 bg-zinc-700' : 'left-[51%] bg-orange-600'}`}></div>
                            </div>
                        </div>
                    </div>

                    {/* Cards Principais */}
                    <div className="p-5 space-y-4">
                        {/* Entradas */}
                        <div className="glass p-5 rounded-2xl border-l-4 border-lime-500">
                            <p className="text-xs text-zinc-400 font-bold uppercase tracking-wider">Faturamento</p>
                            <p className="text-3xl font-black text-lime-400">{formatMoney(income)}</p>
                        </div>
                        
                        {/* Saídas */}
                        <div className="glass p-5 rounded-2xl border-l-4 border-rose-500">
                            <div className="flex justify-between items-end">
                                <div>
                                    <p className="text-xs text-zinc-400 font-bold uppercase tracking-wider">Total Saídas</p>
                                    <p className="text-3xl font-black text-rose-500">{formatMoney(totalExp)}</p>
                                </div>
                                <div className="text-right text-[10px] text-zinc-500">
                                    <div className="bg-zinc-800/50 px-2 py-1 rounded mb-1">Combustível: {formatMoney(variableExp)}</div>
                                    <div className="bg-zinc-800/50 px-2 py-1 rounded">Aluguel: {formatMoney(fixedCost)}</div>
                                </div>
                            </div>
                        </div>

                        {/* Lucro Líquido */}
                        <div className="bg-zinc-800 p-6 rounded-3xl text-center shadow-2xl border border-zinc-700 relative overflow-hidden">
                            <p className="text-sm font-bold text-zinc-400 uppercase tracking-widest">Lucro Real (Líquido)</p>
                            <h2 className={`text-5xl font-black my-3 tracking-tighter ${balance >= 0 ? 'text-purple-400' : 'text-zinc-600'}`}>{formatMoney(balance)}</h2>
                            
                            <div className="h-16 w-full opacity-40 mt-2">
                                <ResponsiveContainer width="100%" height="100%">
                                    <AreaChart data={chartData}>
                                        <defs>
                                            <linearGradient id="colorVal" x1="0" y1="0" x2="0" y2="1">
                                                <stop offset="5%" stopColor="#c084fc" stopOpacity={0.8}/>
                                                <stop offset="95%" stopColor="#c084fc" stopOpacity={0}/>
                                            </linearGradient>
                                        </defs>
                                        <Area type="monotone" dataKey="val" stroke="#c084fc" strokeWidth={3} fill="url(#colorVal)" />
                                    </AreaChart>
                                </ResponsiveContainer>
                            </div>
                        </div>
                    </div>

                    {/* Histórico */}
                    <div className="px-5">
                        <h3 className="text-zinc-500 font-bold text-xs mb-3 uppercase tracking-wider">Extrato {viewMode === 'daily' ? 'de Hoje' : 'do Mês'}</h3>
                        
                        {/* Linha do Aluguel (Automática) */}
                        <div className="flex justify-between items-center p-3 mb-2 bg-zinc-900/30 rounded-xl border border-dashed border-zinc-800">
                            <div className="flex items-center gap-3">
                                <div className="bg-zinc-800 p-2 rounded-full text-zinc-500"><Icons.Car/></div>
                                <div>
                                    <p className="font-bold text-sm text-zinc-400">Aluguel do Carro</p>
                                    <p className="text-[10px] text-zinc-600">Custo Fixo Automático</p>
                                </div>
                            </div>
                            <span className="font-bold text-rose-500/70">- {formatMoney(fixedCost)}</span>
                        </div>

                        {/* Lista de Transações */}
                        {filtered.length === 0 && (
                             <div className="text-center py-6 text-zinc-700 text-sm">Nenhuma corrida lançada ainda.</div>
                        )}

                        {filtered.map(t => (
                            <div key={t.id} className="flex justify-between items-center p-3 mb-2 bg-zinc-900 rounded-xl border border-zinc-800">
                                <div className="flex items-center gap-3">
                                    <div className={`p-2 rounded-full ${t.type==='income'?'bg-lime-900/20 text-lime-500':'bg-rose-900/20 text-rose-500'}`}>{t.type==='income'?<Icons.Car/>:t.category==='MULTA'?<Icons.Alert/>:<Icons.Gas/>}</div>
                                    <div><p className="font-bold text-sm text-white">{t.category}</p><p className="text-[10px] text-zinc-500">{new Date(t.date).toLocaleTimeString([], {hour:'2-digit', minute:'2-digit'})}</p></div>
                                </div>
                                <div className="flex items-center gap-3">
                                    <span className={`font-bold ${t.type==='income'?'text-lime-500':'text-rose-500'}`}>{t.type==='income'?'+':'-'} {formatMoney(t.amount)}</span>
                                    <button onClick={()=>handleDelete(t.id)} className="text-zinc-600 p-2 hover:text-red-500 transition-colors"><Icons.Trash/></button>
                                </div>
                            </div>
                        ))}
                    </div>

                    {/* Botões Flutuantes (Footer) */}
                    <div className="fixed bottom-0 w-full p-4 bg-gradient-to-t from-black via-black to-transparent flex gap-3 z-50">
                        <button onClick={()=>{setTransType('expense'); setShowModal(true)}} className="flex-1 bg-zinc-800 text-rose-500 py-4 rounded-2xl font-black text-lg border border-zinc-700 flex flex-col items-center leading-none shadow-lg active:bg-zinc-700 transition-colors">
                            <span className="mb-1"><Icons.Minus/></span> GASTEI
                        </button>
                        <button onClick={()=>{setTransType('income'); setShowModal(true)}} className="flex-[2] bg-orange-600 text-black py-4 rounded-2xl font-black text-xl flex flex-col items-center leading-none shadow-orange-900/40 shadow-xl active:bg-orange-500 transition-colors">
                            <span className="mb-1"><Icons.Plus/></span> GANHEI
                        </button>
                    </div>

                    {/* Modal de Lançamento */}
                    {showModal && (
                        <div className="fixed inset-0 bg-black/90 backdrop-blur-sm z-50 flex items-end">
                            <div className="w-full bg-[#121214] rounded-t-3xl p-6 border-t border-zinc-800 animate-[slideUp_0.3s_ease-out] shadow-2xl">
                                <div className="flex justify-between mb-6">
                                    <h3 className={`text-xl font-bold ${transType==='income'?'text-lime-500':'text-rose-500'}`}>{transType==='income'?'Lançar Ganho':'Lançar Gasto'}</h3>
                                    <button onClick={()=>setShowModal(false)} className="text-zinc-500 font-bold text-2xl p-2">&times;</button>
                                </div>
                                
                                <div className="bg-black border border-zinc-800 p-4 rounded-2xl flex items-center mb-6">
                                    <span className="text-zinc-500 text-xl font-bold">R$</span>
                                    <input type="number" value={amountStr} onChange={e=>setAmountStr(e.target.value)} placeholder="0,00" autoFocus className="bg-transparent text-right w-full text-4xl font-mono font-bold text-white outline-none"/>
                                </div>

                                <div className="grid grid-cols-2 gap-3 mb-6">
                                    {(transType==='income'?cats.income:cats.expense).map(c=>(
                                        <button key={c.id} onClick={()=>setCategory(c.label)} className={`p-3 rounded-xl border flex items-center gap-2 font-bold transition-all ${category===c.label ? (transType==='income'?'bg-lime-500 text-black border-lime-500':'bg-rose-500 text-white border-rose-500') : 'bg-zinc-900 text-zinc-400 border-zinc-800'}`}>
                                            {c.icon} {c.label}
                                        </button>
                                    ))}
                                </div>

                                <button onClick={handleAdd} disabled={!amountStr||!category} className={`w-full py-4 rounded-xl font-black text-lg shadow-lg transition-all ${!amountStr||!category?'bg-zinc-800 text-zinc-600':(transType==='income'?'bg-lime-500 text-black hover:bg-lime-400':'bg-rose-500 text-white hover:bg-rose-400')}`}>CONFIRMAR</button>
                            </div>
                        </div>
                    )}
                </div>
            );
        };

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>
</body>
</html>
