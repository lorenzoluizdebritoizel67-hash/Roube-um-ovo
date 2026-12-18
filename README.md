-- Roube um Ovo (Steal An Egg): ESP dos ovos + auto roubar + volta pra base.
-- Executar de novo fecha o script.
-- Não vi a estrutura interna do jogo: ele acha os ovos pelo prompt "Steal" (E Steal).
-- Se não achar nada, aperte "Listar prompts" e olhe o console.

local cloneref = cloneref or function(x) return x end
local Players = cloneref(game:GetService("Players"))
local RunService = cloneref(game:GetService("RunService"))
local TweenService = cloneref(game:GetService("TweenService"))
local lp = Players.LocalPlayer

-- ===== AJUSTES =====
local VELOCIDADE = 60                  -- studs/s indo pro ovo e voltando. mais alto = mais risco
local PALAVRAS = { "steal", "roub" }   -- texto do prompt que marca um ovo roubável
local IGNORAR_FALHA = 8                -- segundos sem tentar de novo um ovo que falhou

-- executar de novo desliga a versão anterior
if getgenv().MilkEggCleanup then pcall(getgenv().MilkEggCleanup) end
getgenv().MilkEggGen = (getgenv().MilkEggGen or 0) + 1
local GERACAO = getgenv().MilkEggGen
local function vivo()
	return getgenv().MilkEggGen == GERACAO
end

local estado = { esp = false, auto = false, base = nil }
local conexoes = {}
local destaques = {}   -- [parte] = { hl, gui, lbl }
local falhas = {}      -- [prompt] = os.clock() até quando ignorar
local prompts = {}     -- set de todos os ProximityPrompt do mapa

-- ===== básicos =====
local function getRoot()
	local char = lp.Character
	return char and char:FindFirstChild("HumanoidRootPart")
end

local function estaVivo()
	local char = lp.Character
	local h = char and char:FindFirstChildOfClass("Humanoid")
	return h ~= nil and h.Health > 0
end

local function fmt(n)
	local s = tostring(math.floor(n))
	s = s:reverse():gsub("(%d%d%d)", "%1,"):reverse()
	return (s:gsub("^,", ""))
end

-- ===== achar ovos pelos prompts =====
local function registrar(d)
	if d:IsA("ProximityPrompt") then prompts[d] = true end
end
for _, d in ipairs(workspace:GetDescendants()) do registrar(d) end
table.insert(conexoes, workspace.DescendantAdded:Connect(registrar))
table.insert(conexoes, workspace.DescendantRemoving:Connect(function(d) prompts[d] = nil end))

local function ehPromptDeRoubo(p)
	if not p.Enabled then return false end
	local texto = (p.ActionText .. " " .. p.ObjectText):lower()
	for _, palavra in ipairs(PALAVRAS) do
		if texto:find(palavra, 1, true) then return true end
	end
	return false
end

local function parteDoPrompt(p)
	local a = p.Parent
	if a and a:IsA("BasePart") then return a end
	if a and a:IsA("Attachment") and a.Parent and a.Parent:IsA("BasePart") then return a.Parent end
	local m = p:FindFirstAncestorWhichIsA("Model")
	return m and (m.PrimaryPart or m:FindFirstChildWhichIsA("BasePart", true))
end

-- tamanho do ovo: atributo do modelo ou texto "123 kg" em algum label dele
local function pesoDoOvo(raiz)
	if not raiz then return 0 end
	for _, nome in ipairs({ "Weight", "Size", "Peso", "Kg" }) do
		local v = raiz:GetAttribute(nome)
		if type(v) == "number" then return v end
	end
	local maior, vistos = 0, 0
	for _, d in ipairs(raiz:GetDescendants()) do
		vistos += 1
		if vistos > 200 then break end
		if d:IsA("TextLabel") then
			local n = d.Text:match("([%d%.,]+)%s*[kK][gG]")
			if n then
				local v = tonumber((n:gsub(",", "")))
				if v and v > maior then maior = v end
			end
		end
	end
	return maior
end

local function listarOvos()
	local root = getRoot()
	local lista = {}
	for p in pairs(prompts) do
		if p.Parent and ehPromptDeRoubo(p) then
			local parte = parteDoPrompt(p)
			if parte then
				table.insert(lista, {
					prompt = p,
					parte = parte,
					peso = pesoDoOvo(p:FindFirstAncestorWhichIsA("Model")),
					dist = root and (parte.Position - root.Position).Magnitude or math.huge,
				})
			end
		end
	end
	return lista
end

-- ===== interface =====
local gui = Instance.new("ScreenGui")
gui.Name = "MilkEggGui"
gui.ResetOnSpawn = false
gui.DisplayOrder = 60
gui.Parent = lp:WaitForChild("PlayerGui")

local quadro = Instance.new("Frame", gui)
quadro.Size = UDim2.fromOffset(190, 270)
quadro.Position = UDim2.new(0, 12, 0.25, 0)
quadro.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
quadro.BorderSizePixel = 0
quadro.Active = true
quadro.Draggable = true
Instance.new("UICorner", quadro).CornerRadius = UDim.new(0, 10)
local borda = Instance.new("UIStroke", quadro)
borda.Color = Color3.fromRGB(255, 0, 0)
borda.Thickness = 2

local titulo = Instance.new("TextLabel", quadro)
titulo.Size = UDim2.new(1, 0, 0, 28)
titulo.BackgroundTransparency = 1
titulo.Text = "🥚 Roube um Ovo"
titulo.Font = Enum.Font.Code
titulo.TextSize = 14
titulo.TextColor3 = Color3.fromRGB(255, 0, 0)

local status = Instance.new("TextLabel", quadro)
status.Size = UDim2.new(1, -12, 0, 26)
status.Position = UDim2.new(0, 6, 0, 238)
status.BackgroundTransparency = 1
status.Text = "pronto"
status.Font = Enum.Font.Code
status.TextSize = 11
status.TextColor3 = Color3.fromRGB(200, 200, 200)
status.TextWrapped = true

local function dizer(texto)
	status.Text = texto
end

local function botao(texto, y)
	local b = Instance.new("TextButton", quadro)
	b.Size = UDim2.new(1, -16, 0, 28)
	b.Position = UDim2.new(0, 8, 0, y)
	b.Text = texto
	b.Font = Enum.Font.Code
	b.TextSize = 11
	b.TextColor3 = Color3.fromRGB(255, 200, 200)
	b.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
	b.BorderSizePixel = 0
	Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
	return b
end

local function visual(b, base, ligado)
	b.Text = base .. (ligado and ": ON" or ": OFF")
	b.BackgroundColor3 = ligado and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
end

local espBtn = botao("ESP Ovos: OFF", 32)
local autoBtn = botao("Auto Roubar: OFF", 66)
local marcarBtn = botao("Marcar base (aqui)", 100)
local tpBaseBtn = botao("TP até a base", 134)
local listarBtn = botao("Listar prompts (console)", 168)
local fecharBtn = botao("Fechar", 202)
fecharBtn.BackgroundColor3 = Color3.fromRGB(120, 20, 20)

-- ===== ESP =====
local function limparEsp()
	for parte, d in pairs(destaques) do
		pcall(function()
			d.hl:Destroy()
			d.gui:Destroy()
		end)
		destaques[parte] = nil
	end
end

local function atualizarEsp()
	if not estado.esp then
		limparEsp()
		return
	end
	local vistos = {}
	for _, ovo in ipairs(listarOvos()) do
		vistos[ovo.parte] = true
		local d = destaques[ovo.parte]
		if not d then
			local hl = Instance.new("Highlight")
			hl.FillColor = Color3.fromRGB(255, 220, 0)
			hl.OutlineColor = Color3.fromRGB(255, 255, 255)
			hl.FillTransparency = 0.5
			hl.OutlineTransparency = 0
			hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
			hl.Adornee = ovo.parte
			hl.Parent = ovo.parte

			local bb = Instance.new("BillboardGui")
			bb.Size = UDim2.fromOffset(170, 36)
			bb.StudsOffset = Vector3.new(0, 3, 0)
			bb.AlwaysOnTop = true
			bb.Adornee = ovo.parte
			local lbl = Instance.new("TextLabel", bb)
			lbl.Size = UDim2.fromScale(1, 1)
			lbl.BackgroundTransparency = 1
			lbl.TextColor3 = Color3.fromRGB(255, 255, 0)
			lbl.TextStrokeTransparency = 0
			lbl.Font = Enum.Font.GothamBold
			lbl.TextSize = 13
			bb.Parent = ovo.parte

			d = { hl = hl, gui = bb, lbl = lbl }
			destaques[ovo.parte] = d
		end
		local peso = ovo.peso > 0 and (fmt(ovo.peso) .. " kg | ") or ""
		d.lbl.Text = "🥚 " .. peso .. math.floor(ovo.dist) .. " studs"
	end
	for parte, d in pairs(destaques) do
		if not vistos[parte] then
			pcall(function()
				d.hl:Destroy()
				d.gui:Destroy()
			end)
			destaques[parte] = nil
		end
	end
end

-- ===== movimento (tween, sem colisão) =====
table.insert(conexoes, RunService.Stepped:Connect(function()
	if not estado.auto then return end
	local char = lp.Character
	if not char then return end
	for _, part in ipairs(char:GetDescendants()) do
		if part:IsA("BasePart") then part.CanCollide = false end
	end
end))

local function irPara(destino)
	local root = getRoot()
	if not root then return false end
	local dist = (destino - root.Position).Magnitude
	local tween = TweenService:Create(
		root,
		TweenInfo.new(math.max(dist / VELOCIDADE, 0.05), Enum.EasingStyle.Linear),
		{ CFrame = CFrame.new(destino) }
	)
	tween:Play()
	local inicio = os.clock()
	while tween.PlaybackState == Enum.PlaybackState.Playing
		and vivo() and estado.auto and estaVivo()
		and os.clock() - inicio < 25 do
		task.wait()
	end
	tween:Cancel()
	return vivo() and estado.auto and estaVivo()
end

-- ===== roubar =====
local function acionar(p)
	pcall(function()
		p.HoldDuration = 0
		p.RequiresLineOfSight = false
	end)
	if fireproximityprompt then
		for _ = 1, 3 do
			if not p.Parent or not p.Enabled then break end
			pcall(fireproximityprompt, p)
			task.wait(0.15)
		end
		return true
	end
	-- sem fireproximityprompt: segura o botão do prompt
	local ok = pcall(function()
		p:InputHoldBegin()
		task.wait(p.HoldDuration + 0.15)
		p:InputHoldEnd()
	end)
	return ok
end

local function roubarUm()
	local ovos = listarOvos()
	table.sort(ovos, function(a, b)
		if a.peso ~= b.peso then return a.peso > b.peso end -- o maior primeiro
		return a.dist < b.dist                              -- empate: o mais perto
	end)

	for _, ovo in ipairs(ovos) do
		if (falhas[ovo.prompt] or 0) < os.clock() and ovo.prompt.Parent then
			dizer("indo no ovo (" .. (ovo.peso > 0 and fmt(ovo.peso) .. " kg" or "?") .. ")")
			if not irPara(ovo.parte.Position + Vector3.new(0, 3, 0)) then return end

			dizer("roubando...")
			local ok = acionar(ovo.prompt)
			task.wait(0.3)
			if not ok then
				dizer("sem como acionar o prompt")
				falhas[ovo.prompt] = os.clock() + IGNORAR_FALHA
				return
			end
			-- o prompt some (ou desliga) quando o roubo funciona
			if ovo.prompt.Parent and ovo.prompt.Enabled then
				falhas[ovo.prompt] = os.clock() + IGNORAR_FALHA
			end

			if estado.base then
				dizer("voltando pra base")
				irPara(estado.base + Vector3.new(0, 3, 0))
				task.wait(1) -- o roubo só conta dentro da base
			end
			dizer("pronto")
			return
		end
	end
	dizer("nenhum ovo roubável")
	task.wait(1)
end

-- ===== botões =====
espBtn.MouseButton1Click:Connect(function()
	estado.esp = not estado.esp
	visual(espBtn, "ESP Ovos", estado.esp)
	atualizarEsp()
end)

local function pararAuto()
	estado.auto = false
	visual(autoBtn, "Auto Roubar", false)
	local char = lp.Character
	if char then
		for _, part in ipairs(char:GetChildren()) do
			if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
				part.CanCollide = true
			end
		end
	end
end

autoBtn.MouseButton1Click:Connect(function()
	if estado.auto then
		pararAuto()
		dizer("parado")
		return
	end
	if not estado.base then
		dizer("marque a base primeiro")
		return
	end
	estado.auto = true
	visual(autoBtn, "Auto Roubar", true)
end)

marcarBtn.MouseButton1Click:Connect(function()
	local root = getRoot()
	if root then
		estado.base = root.Position
		dizer("base marcada")
	end
end)

tpBaseBtn.MouseButton1Click:Connect(function()
	local root = getRoot()
	if root and estado.base then
		root.AssemblyLinearVelocity = Vector3.zero
		root.CFrame = CFrame.new(estado.base + Vector3.new(0, 3, 0))
	else
		dizer("sem base marcada")
	end
end)

listarBtn.MouseButton1Click:Connect(function()
	local contagem = {}
	for p in pairs(prompts) do
		local chave = string.format("[%s] [%s]", p.ActionText, p.ObjectText)
		contagem[chave] = (contagem[chave] or 0) + 1
	end
	print("[Milk] ProximityPrompts no mapa:")
	for chave, n in pairs(contagem) do
		print(string.format("  %dx %s", n, chave))
	end
	print("[Milk] ovos roubáveis agora: " .. #listarOvos())
	dizer("lista no console")
end)

local function fechar()
	getgenv().MilkEggGen = (getgenv().MilkEggGen or 0) + 1
	estado.esp = false
	pararAuto()
	limparEsp()
	for _, c in ipairs(conexoes) do
		pcall(function() c:Disconnect() end)
	end
	table.clear(conexoes)
	pcall(function() gui:Destroy() end)
end
getgenv().MilkEggCleanup = fechar
fecharBtn.MouseButton1Click:Connect(fechar)

-- ===== loops =====
task.spawn(function()
	while vivo() do
		task.wait(1)
		pcall(atualizarEsp)
	end
end)

task.spawn(function()
	while vivo() do
		task.wait(0.3)
		if estado.auto and estaVivo() and getRoot() then
			pcall(roubarUm)
		end
	end
end)

-- base automática: onde você está ao executar (use "Marcar base" se não estava nela)
do
	local root = getRoot()
	if root then estado.base = root.Position end
end

task.delay(4, function()
	if vivo() and #listarOvos() == 0 then
		warn("[Milk] nenhum ovo roubável achado. Aperte 'Listar prompts' e veja o console.")
	end
end)
