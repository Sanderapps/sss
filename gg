local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Lighting = game:GetService("Lighting")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer
local Camera = Workspace.CurrentCamera

local Config = {
    EnemyNames = {
        ["Buku Boku"]  = true, ["Buku Buku"]  = true, ["Buku Poku"]  = true,
        ["Buku Toku"]  = true, ["Buku1"]      = true, ["BukuBuku"]   = true,
        ["GhostPirate"]        = true, ["GhostPirateCaptain"] = true,
        ["GhostPirateGunner"]  = true, ["GhostBombardier"]    = true,
        ["GhostGalleon"]       = true,
        ["CorruptCrewman"]  = true, ["CorruptOfficer"] = true,
        ["GolemBoss"]   = true, ["MagmaGolem"] = true,
        ["YetiBoss"]    = true, ["KrakenCutscene"] = true,
        ["MeleeAlien"]  = true, ["RaygunAlien"] = true, ["SmallAlien"] = true,
        ["Shark"]   = true, ["Crab"]    = true, ["Boar"] = true,
        ["Seagull"] = true,
    },

    FriendlyNames = {
        ["Fisherman"] = true, ["Merchant"] = true, ["MerchantBoat"] = true,
        ["Greenbeard"] = true, ["Captain"] = true, ["Survivor"] = true,
        -- Confirmed in-game model names (via console output):
        ["Rival Survivor"] = true,   -- lives inside CreatureContainer!
        ["ProfessorErik"] = true, ["Professor Erik"] = true,
        ["DrMadeline"] = true, ["Dr Madeline"] = true, ["Dr. Madeline"] = true,
        ["Penguin"] = true, ["MukuMuku"] = true, ["Muku"] = true,
        ["Cheer"] = true, ["Chill"] = true, ["Dance"] = true,
        ["Dance1"] = true, ["Dance2"] = true, ["Dance3"] = true,
        ["Laugh"] = true, ["Point"] = true, ["Wave"] = true,
        ["WalkAnim"] = true, ["GameEnding"] = true, ["PiratesShowUp"] = true,
        ["YouPart"] = true, ["StarterCharacter"] = true, ["Characters"] = true,
        ["Player2"] = true, ["Player3"] = true, ["Player4"] = true, ["Player5"] = true,
    },

    ChestNames = {
        "Chest", "SmallChest_Survivor", "LargeChest_Survivor",
        "TreasureChest_01", "TreasureChest_02",
        "Fishermans Chest", "Warrior Chest", "Pirate Chest",
        "MagmaChest", "FrostChest", "AlienChest", "GhostChest",
        "LargeLogChest", "SmallLogChest", "QuestChest",
        "ModernChest_Large", "ModernSmallChest", "TreasureIslandChest",
        "Box",
    },

    AmmoToolBlacklist = {
        "fish", "fishing", "rod", "vara", "bait", "isca", "food", "meat", "chowder", "bucket", "net",
    },
    AmmoToolKeywords = {
        "gun", "pistol", "rifle", "shotgun", "revolver", "musket", "blunderbuss", "cannon", "bow", "crossbow", "ammo", "weapon",
    },
    AmmoValueNames = {
        Ammo = true, CurrentAmmo = true, ClipAmmo = true, Magazine = true, Bullets = true,
    },
    MaxAmmoValueNames = {
        MaxAmmo = true, AmmoMax = true, MagazineSize = true, MagSize = true, ClipSize = true, MaxClip = true,
    },
    FoodKeywords = {
        "chowder","fish","meat","potato","fruit","food",
        "pizza","coconut","banana","apple","steak","egg","berry",
    },
}

Config.ChestSet = {}
for _, n in ipairs(Config.ChestNames) do Config.ChestSet[n] = true end

Config.ChestESPFilters = { "All" }
for _, n in ipairs(Config.ChestNames) do table.insert(Config.ChestESPFilters, n) end

Config.EnemyESPFilters = { "All" }
do
    local names = {}
    for n in pairs(Config.EnemyNames) do table.insert(names, n) end
    table.sort(names)
    for _, n in ipairs(names) do table.insert(Config.EnemyESPFilters, n) end
end

local ENEMY_NAMES = Config.EnemyNames
local CHEST_SET = Config.ChestSet
local CHEST_ESP_FILTERS = Config.ChestESPFilters
local ENEMY_ESP_FILTERS = Config.EnemyESPFilters

local okWindUI, WindUI = pcall(function()
    return loadstring(game:HttpGet(
        "https://raw.githubusercontent.com/Footagesus/WindUI/main/dist/main.lua"
    ))()
end)
if not okWindUI or not WindUI then
    warn("WindUI failed to load", WindUI)
    return
end

local Net, NetReady = nil, false
local LastNetworkFire = 0

local function GetNet()
    if Net and NetReady then return Net end
    for _, desc in pairs(ReplicatedStorage:GetDescendants()) do
        if desc:IsA("ModuleScript") and desc.Name == "Network" then
            local s, m = pcall(require, desc)
            if s then Net = m; NetReady = true; return Net end
        end
    end
    return nil
end

local function SafeFireServer(name, ...)
    local n = GetNet()
    if not n then return false, "Network module not found" end
    if not n.FireServer then return false, "FireServer method not found" end

    local ok, err = pcall(function(...) n:FireServer(name, ...) end, ...)
    if not ok then return false, tostring(err) end
    return true, nil
end

local function SafeInvokeServer(name, ...)
    local n = GetNet()
    if not n then return false, "Network module not found" end
    if not n.InvokeServer then return false, "InvokeServer method not found" end

    local ok, result = pcall(function(...) return n:InvokeServer(name, ...) end, ...)
    if not ok then return false, tostring(result) end
    return true, result
end

local function CanFireNetworkAction()
    local now = os.clock()
    if now - LastNetworkFire < 1 then
        return false, "Wait before sending another network action"
    end
    LastNetworkFire = now
    return true, nil
end

local function NotifyNetworkResult(action, ok, errOrResult)
    if ok then
        Notify("Network", action .. " sent")
    else
        Notify("Network Error", action .. ": " .. tostring(errOrResult))
    end
end

local function GetCharacter() return LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait() end
local function GetHumanoid()
    local c = GetCharacter()
    return c and c:FindFirstChildOfClass("Humanoid")
end
local function GetHRP()
    local c = GetCharacter()
    return c and (c:FindFirstChild("HumanoidRootPart") or c.PrimaryPart)
end
local function Notify(title, content, duration)
    WindUI:Notify({ Title = title or "Exploit", Content = content or "", Duration = duration or 4 })
end

local State = {
    SpeedEnabled = false, SpeedValue = 16,
    FlyEnabled = false, FlySpeed = 80,
    NoclipEnabled = false, InfJumpEnabled = false,
    GodModeEnabled = false, InfAmmoEnabled = false, InfAmmoRunning = false,

    AutoFarmEnabled = false, AutoFarmRunning = false,
    AutoChestEnabled = false, AutoChestRunning = false,
    AutoEatEnabled = false, AutoEatRunning = false,
    AntiAFKEnabled = false,

    PlayerESPEnabled = false, ChestESPEnabled = false, EnemyESPEnabled = false,
    SurvivorESPEnabled = false, ESPRunning = false,
    SelectedChestESP = "All", SelectedEnemyESP = "All",
    FullbrightEnabled = false,
    ScriptRunning = true,

    -- Kill Aura
    AuraKey = Enum.KeyCode.R,      -- tecla padrao
    AuraPersistent = false,        -- false = burst 5s | true = toggle liga/desliga
    AuraActive = false,            -- estado atual da aura persistente
    AuraRunning = false,           -- loop rodando

    -- Debug
    RemoteLoggerEnabled = false,
    CustomRemoteName = nil,
    CustomRemoteArg = nil,

    -- Slots de posição
    PositionSlots = {
        { name = "Slot 1", cframe = nil },
        { name = "Slot 2", cframe = nil },
        { name = "Slot 3", cframe = nil },
        { name = "Slot 4", cframe = nil },
        { name = "Slot 5", cframe = nil },
    },
    ActiveSlotIndex = 1,   -- slot selecionado no momento
    PendingSlotName = nil, -- nome digitado antes de salvar

    -- TP por coordenadas
    TPCoordX = nil,
    TPCoordZ = nil,

    -- Painel de remotes
    RemotePanelVisible = false,
}

local RemoteLog = {}         -- lista de linhas capturadas pelo logger
local OriginalNamecall = nil -- guarda o __namecall original para restaurar
local LoggerHooked = false   -- evita duplo hook
local Connections = {}

local function TrackConnection(conn)
    if conn then table.insert(Connections, conn) end
    return conn
end

local function DisconnectAllConnections()
    for _, conn in ipairs(Connections) do
        if conn then pcall(function() conn:Disconnect() end) end
    end
    table.clear(Connections)
end

local function IsEnemy(model)
    if not model or not model.Parent then return false end
    local name = model.Name

    if ENEMY_NAMES[name] then return true end

    for _, part in pairs(model:GetDescendants()) do
        if part:IsA("BasePart") then
            local cg = part.CollisionGroup
            if cg == "Creature" or cg == "Ghost" then return true end
        end
    end

    local parent = model.Parent
    if parent and (parent.Name == "CreatureContainer" or parent.Name == "Creatures") then
        -- Exclui friendlies que ficam dentro do CreatureContainer
        if name == "Seagull_CLIENT" then return false end
        if Config.FriendlyNames[name] then return false end
        return true
    end

    return false
end

local function IsPlayerCharacter(model)
    for _, plr in pairs(Players:GetPlayers()) do
        if plr.Character == model then return true end
    end
    return false
end

local function GetModelRoot(model)
    return model:FindFirstChild("HumanoidRootPart")
        or model.PrimaryPart
        or model:FindFirstChildWhichIsA("BasePart")
end

local function FindMyRaft()
    local bonfire = Workspace:FindFirstChild("Bonfire", true)
    if bonfire then return bonfire end

    local crafted = Workspace:FindFirstChild("Crafted")
    if crafted then
        local first = crafted:FindFirstChildWhichIsA("Model")
        if first then return first end
    end

    local platforms = Workspace:FindFirstChild("Platforms")
    if platforms then
        local first = platforms:FindFirstChildWhichIsA("BasePart")
        if first then return first.Parent end
    end

    return nil
end

local function GetRaftPosition()
    local raft = FindMyRaft()
    if not raft then return nil end
    if raft:IsA("Model") then
        local root = raft.PrimaryPart or raft:FindFirstChildWhichIsA("BasePart")
        if root then return root.CFrame + Vector3.new(0, 5, 0) end
    elseif raft:IsA("BasePart") then
        return raft.CFrame + Vector3.new(0, 5, 0)
    end
    return nil
end

local FlyBody, FlyGyro

local function SetSpeed(speed)
    local hum = GetHumanoid()
    if hum then hum.WalkSpeed = speed end
end

local function StartFly()
    local hrp = GetHRP()
    if not hrp then return end
    FlyBody = Instance.new("BodyVelocity")
    FlyBody.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
    FlyBody.Velocity = Vector3.zero
    FlyBody.Parent = hrp
    FlyGyro = Instance.new("BodyGyro")
    FlyGyro.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
    FlyGyro.P = 9e4
    FlyGyro.Parent = hrp
    local hum = GetHumanoid()
    if hum then hum.PlatformStand = true end
end

local function StopFly()
    if FlyBody then FlyBody:Destroy(); FlyBody = nil end
    if FlyGyro then FlyGyro:Destroy(); FlyGyro = nil end
    local hum = GetHumanoid()
    if hum then hum.PlatformStand = false end
end

local function UpdateFly()
    if not State.FlyEnabled then return end
    local hrp = GetHRP()
    if not hrp or not FlyBody or not FlyGyro then return end
    local dir = Vector3.zero
    if UserInputService:IsKeyDown(Enum.KeyCode.W) then dir = dir + Camera.CFrame.LookVector end
    if UserInputService:IsKeyDown(Enum.KeyCode.S) then dir = dir - Camera.CFrame.LookVector end
    if UserInputService:IsKeyDown(Enum.KeyCode.A) then dir = dir - Camera.CFrame.RightVector end
    if UserInputService:IsKeyDown(Enum.KeyCode.D) then dir = dir + Camera.CFrame.RightVector end
    if UserInputService:IsKeyDown(Enum.KeyCode.Space) then dir = dir + Vector3.yAxis end
    if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then dir = dir - Vector3.yAxis end
    if dir.Magnitude > 0 then dir = dir.Unit end
    FlyBody.Velocity = dir * State.FlySpeed
    FlyGyro.CFrame = Camera.CFrame
end

local function UpdateNoclip()
    if not State.NoclipEnabled then return end
    local c = GetCharacter()
    if not c then return end
    for _, p in pairs(c:GetDescendants()) do
        if p:IsA("BasePart") then p.CanCollide = false end
    end
end

TrackConnection(UserInputService.JumpRequest:Connect(function()
    if State.InfJumpEnabled then
        local hum = GetHumanoid()
        if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
    end
end))

local godHealthConn, godDiedConn, godCharacterConn

local function DisconnectGodModeSignals()
    if godHealthConn then godHealthConn:Disconnect(); godHealthConn = nil end
    if godDiedConn then godDiedConn:Disconnect(); godDiedConn = nil end
    if godCharacterConn then godCharacterConn:Disconnect(); godCharacterConn = nil end
end

local function ApplyGodMode(character)
    if not State.GodModeEnabled then return end
    local c = character or LocalPlayer.Character
    if not c then return end

    local hum = c:FindFirstChildOfClass("Humanoid")
    if hum then
        hum.BreakJointsOnDeath = false
        hum:SetStateEnabled(Enum.HumanoidStateType.Dead, false)
        if hum.MaxHealth < 1000000 then hum.MaxHealth = 1000000 end
        if hum.Health < hum.MaxHealth then hum.Health = hum.MaxHealth end
    end

    if c:GetAttribute("Dead") then c:SetAttribute("Dead", false) end
    if c:GetAttribute("Downed") then c:SetAttribute("Downed", false) end
    if c:GetAttribute("Ragdoll") then c:SetAttribute("Ragdoll", false) end
end

local function BindGodModeCharacter(character)
    if godHealthConn then godHealthConn:Disconnect(); godHealthConn = nil end
    if godDiedConn then godDiedConn:Disconnect(); godDiedConn = nil end

    local hum = character and character:FindFirstChildOfClass("Humanoid")
    if not hum then return end

    godHealthConn = TrackConnection(hum.HealthChanged:Connect(function()
        ApplyGodMode(character)
    end))
    godDiedConn = TrackConnection(hum.Died:Connect(function()
        ApplyGodMode(character)
    end))

    ApplyGodMode(character)
end

local function StartGodMode()
    DisconnectGodModeSignals()
    State.GodModeEnabled = true
    godCharacterConn = TrackConnection(LocalPlayer.CharacterAdded:Connect(function(character)
        task.wait(0.25)
        BindGodModeCharacter(character)
    end))
    BindGodModeCharacter(LocalPlayer.Character)
end

local function StopGodMode()
    State.GodModeEnabled = false
    DisconnectGodModeSignals()
    local hum = GetHumanoid()
    if hum then hum:SetStateEnabled(Enum.HumanoidStateType.Dead, true) end
end

local function UpdateGodMode()
    ApplyGodMode(LocalPlayer.Character)
end

local antiIdleConn
local function StartAntiAFK()
    local vu = game:GetService("VirtualUser")
    antiIdleConn = TrackConnection(LocalPlayer.Idled:Connect(function()
        vu:Button2Down(Vector2.zero, Camera.CFrame)
        task.wait(1)
        vu:Button2Up(Vector2.zero, Camera.CFrame)
    end))
end
local function StopAntiAFK()
    if antiIdleConn then antiIdleConn:Disconnect(); antiIdleConn = nil end
end

local function TeleportTo(cf)
    local hrp = GetHRP()
    if hrp then hrp.CFrame = cf end
end

local function TeleportToPlayer(targetName)
    for _, plr in pairs(Players:GetPlayers()) do
        if plr.Name == targetName or plr.DisplayName == targetName then
            if plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
                TeleportTo(plr.Character.HumanoidRootPart.CFrame + Vector3.new(0, 3, 0))
                Notify("Teleport", "Teleported to " .. plr.DisplayName)
                return
            end
        end
    end
    Notify("Teleport", "Player not found")
end

-- ============================================================
-- KILL AURA SYSTEM
-- ============================================================

-- Ativa todas as tools equipadas no personagem uma vez
local function ActivateEquippedTools()
    local c = GetCharacter()
    if not c then return end
    for _, t in pairs(c:GetChildren()) do
        if t:IsA("Tool") then
            pcall(function() t:Activate() end)
        end
    end
end

-- Burst: ativa por 5 segundos (50x a cada 0.1s) e para sozinho
local function FireKillAuraBurst()
    task.spawn(function()
        for _ = 1, 50 do
            ActivateEquippedTools()
            task.wait(0.1)
        end
    end)
    Notify("Kill Aura", "Burst 5s ativado! [" .. State.AuraKey.Name .. "]")
end

-- Loop da aura persistente
local function KillAuraPersistentLoop()
    if State.AuraRunning then return end
    State.AuraRunning = true
    while State.AuraActive and State.ScriptRunning do
        ActivateEquippedTools()
        task.wait(0.1)
    end
    State.AuraRunning = false
end

-- Função principal chamada pela tecla e pelo botão
local function ToggleAura()
    if State.AuraPersistent then
        -- Modo persistente: R liga / R desliga
        State.AuraActive = not State.AuraActive
        if State.AuraActive then
            task.spawn(KillAuraPersistentLoop)
            Notify("Kill Aura", "Persistente LIGADA [" .. State.AuraKey.Name .. " p/ desligar]")
        else
            Notify("Kill Aura", "Persistente DESLIGADA")
        end
    else
        -- Modo burst: 5 segundos e para
        FireKillAuraBurst()
    end
end

-- ============================================================
-- ESP SYSTEM
-- ============================================================

local espFolder = nil

local function GetESPFolder()
    if espFolder and espFolder.Parent then return espFolder end
    espFolder = Instance.new("Folder")
    espFolder.Name = "ESP_100Days"
    espFolder.Parent = game.CoreGui
    return espFolder
end

local function ClearESP()
    if espFolder then espFolder:ClearAllChildren() end
end

local function CreateHighlight(parent, color, label)
    local hl = Instance.new("Highlight")
    hl.FillColor = color
    hl.OutlineColor = Color3.new(1,1,1)
    hl.FillTransparency = 0.65
    hl.OutlineTransparency = 0.3
    hl.Adornee = parent
    hl.Parent = GetESPFolder()
    if label then
        local bb = Instance.new("BillboardGui")
        bb.Size = UDim2.new(0, 200, 0, 50)
        bb.StudsOffset = Vector3.new(0, 3, 0)
        bb.AlwaysOnTop = true
        bb.Adornee = parent:IsA("Model") and (parent.PrimaryPart or parent:FindFirstChildWhichIsA("BasePart")) or parent
        bb.Parent = GetESPFolder()
        local tl = Instance.new("TextLabel")
        tl.Size = UDim2.new(1, 0, 1, 0)
        tl.BackgroundTransparency = 1
        tl.TextColor3 = color
        tl.TextStrokeTransparency = 0.4
        tl.Text = label
        tl.Font = Enum.Font.GothamBold
        tl.TextSize = 14
        tl.Parent = bb
    end
    return hl
end

local function AnyESPEnabled()
    return State.PlayerESPEnabled or State.ChestESPEnabled
        or State.EnemyESPEnabled or State.SurvivorESPEnabled
end

-- === SURVIVOR TRACKING SYSTEM ===
-- Roblox StreamingEnabled só carrega modelos próximos.
-- Cacheamos survivors conforme aparecem e guardamos última posição.
local SurvivorNames = {
    ["Rival Survivor"] = true,  -- confirmado via console
    ["Survivor"] = true,
    ["Fisherman"] = true,
    ["ProfessorErik"] = true, ["Professor Erik"] = true,
    ["DrMadeline"] = true, ["Dr Madeline"] = true, ["Dr. Madeline"] = true,
}
local SurvivorCache = {}  -- key = tostring(model), value = {name, pos, model, drawing}

local function RemoveSurvivorDrawing(key)
    local entry = SurvivorCache[key]
    if entry and entry.drawing then
        pcall(function() entry.drawing:Remove() end)
        entry.drawing = nil
    end
end

local function MakeSurvivorDrawing()
    local ok, d = pcall(function() return Drawing.new("Text") end)
    if not ok then return nil end
    d.Color = Color3.fromRGB(0, 255, 100)
    d.Size = 15
    d.Outline = true
    d.OutlineColor = Color3.new(0, 0, 0)
    d.Visible = false
    return d
end

local function TrackSurvivor(model)
    local key = tostring(model)
    if SurvivorCache[key] then return end
    local root = GetModelRoot(model)
    if not root then return end
    local entry = { name = model.Name, pos = root.Position, model = model, drawing = MakeSurvivorDrawing() }
    SurvivorCache[key] = entry
    model.AncestryChanged:Connect(function()
        if not model.Parent then entry.model = nil end
    end)
end

-- Captura survivors instantaneamente quando carregam no streaming
TrackConnection(Workspace.DescendantAdded:Connect(function(obj)
    if obj:IsA("Model") and SurvivorNames[obj.Name] then
        task.defer(function()
            if not obj.Parent then return end
            TrackSurvivor(obj)
            if State.SurvivorESPEnabled then
                local hum = obj:FindFirstChildOfClass("Humanoid")
                if hum and hum.Health > 0 then
                    CreateHighlight(obj, Color3.fromRGB(0, 255, 100), obj.Name)
                end
            end
        end)
    end
end))

-- RenderStepped: Drawing labels para survivors fora do range de streaming
TrackConnection(RunService.RenderStepped:Connect(function()
    for key, entry in pairs(SurvivorCache) do
        local d = entry.drawing
        if not d then continue end
        if not State.SurvivorESPEnabled then
            d.Visible = false
            continue
        end
        if entry.model and entry.model.Parent then
            local root = GetModelRoot(entry.model)
            if root then entry.pos = root.Position end
            d.Visible = false  -- Highlight cobre enquanto carregado
        else
            -- Fora do range: mostra label com última posição conhecida
            if entry.pos then
                local screenPos, onScreen = Camera:WorldToViewportPoint(entry.pos)
                if onScreen and screenPos.Z > 0 then
                    d.Position = Vector2.new(screenPos.X, screenPos.Y - 10)
                    local hrp = GetHRP()
                    local distStr = ""
                    if hrp then
                        local dist = math.floor((entry.pos - hrp.Position).Magnitude)
                        distStr = " [" .. dist .. "m]"
                    end
                    d.Text = ">> " .. entry.name .. distStr .. " [fora do range]"
                    d.Visible = true
                else
                    d.Visible = false
                end
            end
        end
    end
end))

local function UpdateESP()
    ClearESP()
    if not AnyESPEnabled() then return end

    if State.PlayerESPEnabled then
        for _, plr in pairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer and plr.Character then
                CreateHighlight(plr.Character, Color3.fromRGB(255, 50, 50), plr.DisplayName)
            end
        end
    end

    if State.ChestESPEnabled then
        local chestsFolder = Workspace:FindFirstChild("Chests")
        if chestsFolder then
            for _, obj in pairs(chestsFolder:GetChildren()) do
                if obj:IsA("Model") and (State.SelectedChestESP == "All" or obj.Name == State.SelectedChestESP) then
                    CreateHighlight(obj, Color3.fromRGB(255, 215, 0), obj.Name)
                end
            end
        end
    end

    if State.EnemyESPEnabled then
        local enemiesFolder = Workspace:FindFirstChild("Enemies") or Workspace:FindFirstChild("Creatures") or Workspace:FindFirstChild("CreatureContainer")
        if enemiesFolder then
            for _, obj in pairs(enemiesFolder:GetDescendants()) do
                if obj:IsA("Model") and IsEnemy(obj)
                    and (State.SelectedEnemyESP == "All" or obj.Name == State.SelectedEnemyESP) then
                    local hum = obj:FindFirstChildOfClass("Humanoid")
                    if hum and hum.Health > 0 then
                        CreateHighlight(obj, Color3.fromRGB(255, 0, 0), obj.Name)
                    end
                end
            end
        else
            for _, obj in pairs(Workspace:GetDescendants()) do
                if obj:IsA("Model") and IsEnemy(obj)
                    and (State.SelectedEnemyESP == "All" or obj.Name == State.SelectedEnemyESP) then
                    local hum = obj:FindFirstChildOfClass("Humanoid")
                    if hum and hum.Health > 0 then
                        CreateHighlight(obj, Color3.fromRGB(255, 0, 0), obj.Name)
                    end
                end
            end
        end
    end

    if State.SurvivorESPEnabled then
        for _, obj in pairs(Workspace:GetDescendants()) do
            if obj:IsA("Model") and SurvivorNames[obj.Name] then
                local hum = obj:FindFirstChildOfClass("Humanoid")
                if hum and hum.Health > 0 then
                    CreateHighlight(obj, Color3.fromRGB(0, 255, 100), obj.Name)
                    TrackSurvivor(obj)
                end
            end
        end
    end
end

local function RefreshESP()
    if AnyESPEnabled() then UpdateESP() else ClearESP() end
end

local origLighting = {}
local function EnableFullbright()
    origLighting.Ambient = Lighting.Ambient
    origLighting.Brightness = Lighting.Brightness
    origLighting.ClockTime = Lighting.ClockTime
    origLighting.FogEnd = Lighting.FogEnd
    origLighting.GlobalShadows = Lighting.GlobalShadows
    Lighting.Ambient = Color3.new(1, 1, 1)
    Lighting.Brightness = 2
    Lighting.ClockTime = 14
    Lighting.FogEnd = 1e6
    Lighting.GlobalShadows = false
    for _, v in pairs(Lighting:GetChildren()) do
        if v:IsA("Atmosphere") then v.Density = 0 end
    end
end
local function DisableFullbright()
    for k, v in pairs(origLighting) do Lighting[k] = v end
end

local function AutoFarmLoop()
    State.AutoFarmRunning = true
    while State.AutoFarmEnabled do
        local hrp = GetHRP()
        if not hrp then task.wait(1); continue end

        local closest, closestDist = nil, math.huge
        for _, obj in pairs(Workspace:GetDescendants()) do
            if not State.AutoFarmEnabled then break end
            if obj:IsA("Humanoid") and obj.Health > 0 then
                local model = obj.Parent
                if model and not IsPlayerCharacter(model) and IsEnemy(model) then
                    local root = GetModelRoot(model)
                    if root then
                        local d = (root.Position - hrp.Position).Magnitude
                        if d < closestDist then
                            closestDist = d
                            closest = root
                        end
                    end
                end
            end
        end

        if closest and State.AutoFarmEnabled then
            if closestDist > 8 then
                TeleportTo(closest.CFrame + Vector3.new(0, 2, 0))
                task.wait(0.15)
            end
            local char = GetCharacter()
            if char then
                for _, tool in pairs(char:GetChildren()) do
                    if tool:IsA("Tool") then tool:Activate() end
                end
            end
        end
        task.wait(0.35)
    end
    State.AutoFarmRunning = false
end

local function AutoChestLoop()
    State.AutoChestRunning = true
    while State.AutoChestEnabled do
        local hrp = GetHRP()
        if not hrp then task.wait(1); continue end

        local bestChest, bestDist, bestPrompt = nil, math.huge, nil
        local chestsFolder = Workspace:FindFirstChild("Chests")
        local searchIn = chestsFolder and chestsFolder:GetChildren() or {}

        for _, obj in pairs(Workspace:GetChildren()) do
            if obj:IsA("Model") and CHEST_SET[obj.Name] then
                table.insert(searchIn, obj)
            end
        end

        for _, obj in pairs(searchIn) do
            if not State.AutoChestEnabled then break end
            if obj:IsA("Model") and CHEST_SET[obj.Name] then
                local prompt = nil
                for _, d in pairs(obj:GetDescendants()) do
                    if d:IsA("ProximityPrompt") and d.Enabled then
                        prompt = d; break
                    end
                end
                if prompt then
                    local root = GetModelRoot(obj) or obj:FindFirstChildWhichIsA("BasePart")
                    if root then
                        local d = (root.Position - hrp.Position).Magnitude
                        if d < bestDist then
                            bestDist = d
                            bestChest = root
                            bestPrompt = prompt
                        end
                    end
                end
            end
        end

        if bestChest and bestPrompt and State.AutoChestEnabled then
            TeleportTo(bestChest.CFrame + Vector3.new(0, 2, 0))
            task.wait(0.3)
            if State.AutoChestEnabled and bestPrompt and bestPrompt.Parent then
                fireproximityprompt(bestPrompt)
            end
            task.wait(0.6)
        else
            task.wait(1.5)
        end
    end
    State.AutoChestRunning = false
end

local function ToolNameHasAny(tool, list)
    local name = tool.Name:lower()
    for _, word in ipairs(list) do
        if name:find(word, 1, true) then return true end
    end
    return false
end

local function IsAmmoTool(tool)
    if not tool or not tool:IsA("Tool") then return false end
    if ToolNameHasAny(tool, Config.AmmoToolBlacklist) then return false end
    if tool:GetAttribute("UsesAmmo") == true or tool:GetAttribute("InfiniteAmmo") == true then return true end
    if ToolNameHasAny(tool, Config.AmmoToolKeywords) then return true end

    for _, d in pairs(tool:GetDescendants()) do
        if (d:IsA("IntValue") or d:IsA("NumberValue")) and Config.MaxAmmoValueNames[d.Name] then
            return true
        end
    end
    return false
end

local function GetMaxAmmoForTool(tool)
    local attrMax = tonumber(tool:GetAttribute("MaxAmmo") or tool:GetAttribute("MagazineSize") or tool:GetAttribute("ClipSize"))
    if attrMax and attrMax > 0 then return math.floor(attrMax) end

    for _, d in pairs(tool:GetDescendants()) do
        if (d:IsA("IntValue") or d:IsA("NumberValue")) and Config.MaxAmmoValueNames[d.Name] and tonumber(d.Value) and d.Value > 0 then
            return math.floor(d.Value)
        end
    end
    return nil
end

local function PatchAmmoTool(tool)
    if not IsAmmoTool(tool) then return false end

    local maxAmmo = GetMaxAmmoForTool(tool)
    local patched = false
    for _, d in pairs(tool:GetDescendants()) do
        if (d:IsA("IntValue") or d:IsA("NumberValue")) and Config.AmmoValueNames[d.Name] then
            local target = maxAmmo or math.max(tonumber(d.Value) or 0, 30)
            if d.Value < target then d.Value = target end
            patched = true
        end
    end
    return patched
end

local function PatchAllAmmoTools()
    local c = GetCharacter()
    if c then
        for _, tool in pairs(c:GetChildren()) do PatchAmmoTool(tool) end
    end
    for _, tool in pairs(LocalPlayer.Backpack:GetChildren()) do
        PatchAmmoTool(tool)
    end
end

local function InfiniteAmmoLoop()
    if State.InfAmmoRunning then return end
    State.InfAmmoRunning = true
    while State.InfAmmoEnabled do
        PatchAllAmmoTools()
        task.wait(0.25)
    end
    State.InfAmmoRunning = false
end

local function AutoEatLoop()
    State.AutoEatRunning = true
    while State.AutoEatEnabled do
        local hum = GetHumanoid()
        if hum and hum.Health < hum.MaxHealth * 0.7 then
            for _, tool in pairs(LocalPlayer.Backpack:GetChildren()) do
                if not State.AutoEatEnabled then break end
                local tName = tool.Name:lower()
                for _, kw in ipairs(Config.FoodKeywords) do
                    if tName:find(kw) then
                        hum:EquipTool(tool)
                        task.wait(0.1)
                        tool:Activate()
                        task.wait(0.3)
                        break
                    end
                end
            end
        end
        task.wait(2)
    end
    State.AutoEatRunning = false
end

TrackConnection(RunService.Stepped:Connect(function()
    if State.SpeedEnabled then SetSpeed(State.SpeedValue) end
    if State.FlyEnabled then UpdateFly() end
    if State.NoclipEnabled then UpdateNoclip() end
    if State.GodModeEnabled then UpdateGodMode() end
end))

-- Keybind da Kill Aura (funciona sem abrir o menu)
TrackConnection(UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end  -- ignora se estiver digitando no chat
    if input.KeyCode == State.AuraKey then
        ToggleAura()
    end
    -- Keybind B — toggle Auto Chest sem abrir menu
    if input.KeyCode == Enum.KeyCode.B then
        State.AutoChestEnabled = not State.AutoChestEnabled
        if State.AutoChestEnabled then
            if not State.AutoChestRunning then task.spawn(AutoChestLoop) end
            Notify("Auto Baú", "ATIVADO [B]")
        else
            Notify("Auto Baú", "DESATIVADO [B]")
        end
    end
end))

local function StartESPUpdater()
    if State.ESPRunning then return end
    State.ESPRunning = true
    task.spawn(function()
        while State.ScriptRunning and (State.PlayerESPEnabled or State.ChestESPEnabled
            or State.EnemyESPEnabled or State.SurvivorESPEnabled) do
            UpdateESP()
            task.wait(3)
        end
        State.ESPRunning = false
        ClearESP()
    end)
end

-- ============================================================
-- SLOTS DE POSIÇÃO
-- ============================================================

local function SavePositionSlot(index)
    local hrp = GetHRP()
    if not hrp then Notify("Posição", "Personagem não encontrado"); return end
    local slot = State.PositionSlots[index]
    slot.cframe = hrp.CFrame
    local name = State.PendingSlotName and State.PendingSlotName ~= "" and State.PendingSlotName or slot.name
    slot.name = name
    State.PendingSlotName = nil
    local pos = hrp.CFrame.Position
    Notify("Posição Salva", ("[%s] X=%.0f Z=%.0f"):format(slot.name, pos.X, pos.Z))
end

local function TeleportToSlot(index)
    local slot = State.PositionSlots[index]
    if not slot.cframe then
        Notify("Posição", "Slot " .. index .. " está vazio")
        return
    end
    TeleportTo(slot.cframe)
    local pos = slot.cframe.Position
    Notify("Teleporte", ("[%s] X=%.0f Z=%.0f"):format(slot.name, pos.X, pos.Z))
end

local function DeletePositionSlot(index)
    local slot = State.PositionSlots[index]
    local oldName = slot.name
    slot.cframe = nil
    slot.name = "Slot " .. index
    Notify("Posição", oldName .. " apagado")
end

local function GetSlotLabel(index)
    local slot = State.PositionSlots[index]
    if slot.cframe then
        local pos = slot.cframe.Position
        return ("[%s] X=%.0f Z=%.0f"):format(slot.name, pos.X, pos.Z)
    end
    return "[" .. slot.name .. "] — vazio"
end

-- ============================================================
-- TELEPORTE POR COORDENADAS
-- ============================================================

local function TeleportToCoords()
    local x = tonumber(State.TPCoordX)
    local z = tonumber(State.TPCoordZ)
    if not x or not z then
        Notify("TP Coordenadas", "X e Z precisam ser números válidos")
        return
    end
    local hrp = GetHRP()
    local y = hrp and hrp.Position.Y or 50
    TeleportTo(CFrame.new(x, y, z))
    Notify("TP Coordenadas", ("X=%.0f Z=%.0f"):format(x, z))
end

local function CaptureCurrentCoords()
    local hrp = GetHRP()
    if not hrp then Notify("Coordenadas", "Personagem não encontrado"); return end
    local pos = hrp.Position
    State.TPCoordX = tostring(math.floor(pos.X))
    State.TPCoordZ = tostring(math.floor(pos.Z))
    Notify("Coordenadas", ("X=%.0f  Z=%.0f — copiado para os campos"):format(pos.X, pos.Z))
    return State.TPCoordX, State.TPCoordZ
end

-- ============================================================
-- PAINEL FLUTUANTE DE REMOTES
-- ============================================================

local RemotePanel = nil
local RemotePanelLines = {}

local function CreateRemotePanel()
    if RemotePanel and RemotePanel.Parent then return end

    local sg = Instance.new("ScreenGui")
    sg.Name = "RemotePanel_100Days"
    sg.ResetOnSpawn = false
    sg.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    sg.Parent = game.CoreGui

    local frame = Instance.new("Frame")
    frame.Name = "Panel"
    frame.Size = UDim2.new(0, 420, 0, 320)
    frame.Position = UDim2.new(1, -430, 0, 10)
    frame.BackgroundColor3 = Color3.fromRGB(10, 10, 15)
    frame.BackgroundTransparency = 0.15
    frame.BorderSizePixel = 0
    frame.Parent = sg

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = frame

    local stroke = Instance.new("UIStroke")
    stroke.Color = Color3.fromHex("#00d4ff")
    stroke.Thickness = 1.5
    stroke.Parent = frame

    -- Header
    local header = Instance.new("TextLabel")
    header.Size = UDim2.new(1, 0, 0, 28)
    header.Position = UDim2.new(0, 0, 0, 0)
    header.BackgroundColor3 = Color3.fromHex("#00d4ff")
    header.BackgroundTransparency = 0.6
    header.BorderSizePixel = 0
    header.Text = "  Remote Logger — ao vivo"
    header.TextColor3 = Color3.new(1, 1, 1)
    header.TextXAlignment = Enum.TextXAlignment.Left
    header.Font = Enum.Font.GothamBold
    header.TextSize = 13
    header.Parent = frame

    -- Área de linhas
    local scroll = Instance.new("ScrollingFrame")
    scroll.Name = "Lines"
    scroll.Size = UDim2.new(1, -8, 1, -36)
    scroll.Position = UDim2.new(0, 4, 0, 32)
    scroll.BackgroundTransparency = 1
    scroll.BorderSizePixel = 0
    scroll.ScrollBarThickness = 4
    scroll.ScrollBarImageColor3 = Color3.fromHex("#00d4ff")
    scroll.CanvasSize = UDim2.new(0, 0, 0, 0)
    scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
    scroll.Parent = frame

    local layout = Instance.new("UIListLayout")
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.Padding = UDim.new(0, 1)
    layout.Parent = scroll

    RemotePanel = sg
    RemotePanelLines = {}

    -- Draggable
    local dragging, dragStart, startPos = false, nil, nil
    header.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
            dragStart = i.Position
            startPos = frame.Position
        end
    end)
    UserInputService.InputChanged:Connect(function(i)
        if dragging and i.UserInputType == Enum.UserInputType.MouseMovement then
            local delta = i.Position - dragStart
            frame.Position = UDim2.new(
                startPos.X.Scale, startPos.X.Offset + delta.X,
                startPos.Y.Scale, startPos.Y.Offset + delta.Y
            )
        end
    end)
    UserInputService.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
    end)
end

local function DestroyRemotePanel()
    if RemotePanel then
        pcall(function() RemotePanel:Destroy() end)
        RemotePanel = nil
        RemotePanelLines = {}
    end
end

local function UpdateRemotePanel()
    if not RemotePanel or not RemotePanel.Parent then return end
    local scroll = RemotePanel.Panel.Lines

    -- mostra apenas as últimas 20 linhas do log
    local total = #RemoteLog
    local start = math.max(1, total - 19)

    -- limpa linhas antigas
    for _, child in pairs(scroll:GetChildren()) do
        if child:IsA("TextLabel") then child:Destroy() end
    end
    RemotePanelLines = {}

    for i = start, total do
        local line = RemoteLog[i]
        local lbl = Instance.new("TextLabel")
        lbl.LayoutOrder = i
        lbl.Size = UDim2.new(1, -4, 0, 18)
        lbl.BackgroundTransparency = i % 2 == 0 and 0.92 or 1
        lbl.BackgroundColor3 = Color3.fromHex("#00d4ff")
        lbl.BorderSizePixel = 0
        lbl.Text = " " .. (line or "")
        lbl.TextColor3 = Color3.fromRGB(180, 255, 200)
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        lbl.Font = Enum.Font.Code
        lbl.TextSize = 11
        lbl.TextTruncate = Enum.TextTruncate.AtEnd
        lbl.Parent = scroll
        table.insert(RemotePanelLines, lbl)
    end

    -- scroll para o final automaticamente
    scroll.CanvasPosition = Vector2.new(0, math.huge)
end

-- Atualiza o painel a cada 0.5s enquanto visível
task.spawn(function()
    while true do
        task.wait(0.5)
        if State.RemotePanelVisible and State.RemoteLoggerEnabled then
            UpdateRemotePanel()
        end
    end
end)

-- ============================================================
-- REMOTE LOGGER
-- ============================================================

local function AddLogLine(line)
    table.insert(RemoteLog, os.date("[%H:%M:%S] ") .. line)
    if #RemoteLog > 500 then table.remove(RemoteLog, 1) end
end

local function StartRemoteLogger()
    if LoggerHooked then return end
    local ok, mt = pcall(getrawmetatable, game)
    if not ok or not mt then
        Notify("Logger", "getrawmetatable nao disponivel neste executor")
        return
    end
    OriginalNamecall = mt.__namecall
    pcall(setreadonly, mt, false)
    mt.__namecall = function(self, ...)
        local method = getnamecallmethod()
        if State.RemoteLoggerEnabled and (method == "FireServer" or method == "InvokeServer"
            or method == "FireAllClients" or method == "FireClient") then
            local args = {...}
            local parts = { "[" .. method .. "]", tostring(self:GetFullName()) }
            for _, v in ipairs(args) do table.insert(parts, tostring(v)) end
            AddLogLine(table.concat(parts, "  |  "))
        end
        return OriginalNamecall(self, ...)
    end
    pcall(setreadonly, mt, true)
    LoggerHooked = true
end

local function StopRemoteLogger()
    if not LoggerHooked then return end
    local ok, mt = pcall(getrawmetatable, game)
    if not ok or not mt then return end
    pcall(setreadonly, mt, false)
    if OriginalNamecall then mt.__namecall = OriginalNamecall; OriginalNamecall = nil end
    pcall(setreadonly, mt, true)
    LoggerHooked = false
end

local function SaveLog()
    if #RemoteLog == 0 then Notify("Logger", "Nenhum remote capturado ainda"); return end
    local ok, err = pcall(writefile, "remote_log.txt", table.concat(RemoteLog, "\n"))
    if ok then
        Notify("Logger", "Log salvo em remote_log.txt (" .. #RemoteLog .. " linhas)")
    else
        Notify("Logger Erro", tostring(err))
    end
end

local function ClearLog()
    table.clear(RemoteLog)
    Notify("Logger", "Log limpo")
end

-- ============================================================
-- DUMP FUNCTIONS
-- ============================================================

local function DumpInventoryTools()
    AddLogLine("=== DUMP TOOLS ===")
    local found = 0
    local function dumpTool(tool)
        found = found + 1
        local line = "TOOL: " .. tool.Name
        AddLogLine(line); print(line)
        for k, v in pairs(tool:GetAttributes()) do
            local s = "  Atributo: " .. tostring(k) .. " = " .. tostring(v)
            AddLogLine(s); print(s)
        end
        for _, d in pairs(tool:GetDescendants()) do
            if d:IsA("IntValue") or d:IsA("NumberValue")
            or d:IsA("StringValue") or d:IsA("BoolValue") then
                local s = "  Valor: " .. d.Name .. " = " .. tostring(d.Value)
                AddLogLine(s); print(s)
            end
            if d:IsA("RemoteEvent") or d:IsA("RemoteFunction") then
                local s = "  Remote: [" .. d.ClassName .. "] " .. d:GetFullName()
                AddLogLine(s); print(s)
            end
        end
    end
    for _, tool in pairs(LocalPlayer.Backpack:GetChildren()) do
        if tool:IsA("Tool") then dumpTool(tool) end
    end
    local c = LocalPlayer.Character
    if c then
        for _, tool in pairs(c:GetChildren()) do
            if tool:IsA("Tool") then dumpTool(tool) end
        end
    end
    if found == 0 then
        Notify("Dump Tools", "Nenhuma tool encontrada no inventario")
    else
        Notify("Dump Tools", found .. " tool(s) impressas no log")
    end
end

local function DumpPlayerValues()
    AddLogLine("=== DUMP VALORES DO PLAYER ===")
    local found = 0
    local function scanFolder(obj, prefix)
        for _, child in pairs(obj:GetChildren()) do
            if child:IsA("IntValue") or child:IsA("NumberValue")
            or child:IsA("StringValue") or child:IsA("BoolValue") then
                found = found + 1
                local s = prefix .. child.Name .. " [" .. child.ClassName .. "] = " .. tostring(child.Value)
                AddLogLine(s); print(s)
            elseif child:IsA("Folder") or child:IsA("Configuration") then
                scanFolder(child, prefix .. child.Name .. "/")
            end
        end
    end
    scanFolder(LocalPlayer, "Player/")
    for k, v in pairs(LocalPlayer:GetAttributes()) do
        found = found + 1
        local s = "Atributo Player: " .. tostring(k) .. " = " .. tostring(v)
        AddLogLine(s); print(s)
    end
    if found == 0 then
        Notify("Dump Valores", "Nenhum valor encontrado no player")
    else
        Notify("Dump Valores", found .. " valor(es) impressos no log")
    end
end

local function DumpRemotes()
    AddLogLine("=== DUMP REMOTES ===")
    local found = 0
    for _, obj in pairs(ReplicatedStorage:GetDescendants()) do
        if obj:IsA("RemoteEvent") or obj:IsA("RemoteFunction") or obj:IsA("BindableEvent") then
            found = found + 1
            local s = "[" .. obj.ClassName .. "] " .. obj:GetFullName()
            AddLogLine(s); print(s)
        end
    end
    if found == 0 then
        Notify("Dump Remotes", "Nenhum remote encontrado no ReplicatedStorage")
    else
        Notify("Dump Remotes", found .. " remote(s) impressos no log")
    end
end

local function DumpWorkspaceStructure()
    AddLogLine("=== DUMP WORKSPACE (nivel 1-2) ===")
    local found = 0
    for _, child in pairs(Workspace:GetChildren()) do
        found = found + 1
        local s = "WS/" .. child.Name .. " [" .. child.ClassName .. "]"
        AddLogLine(s); print(s)
        for _, sub in pairs(child:GetChildren()) do
            local s2 = "  WS/" .. child.Name .. "/" .. sub.Name .. " [" .. sub.ClassName .. "]"
            AddLogLine(s2); print(s2)
        end
    end
    Notify("Dump Workspace", found .. " objeto(s) de nivel 1 impressos no log")
end

-- ============================================================
-- UI
-- ============================================================

local Window = WindUI:CreateWindow({
    Title = "100 Dias no Mar | Ferramentas de Teste",
    Icon = "anchor",
    Folder = "StarExploit_100Days",
    Size = UDim2.fromOffset(520, 420),
    OpenButton = {
        Title = "Abrir",
        CornerRadius = UDim.new(1, 0),
        StrokeThickness = 2,
        Enabled = true,
        Draggable = true,
        Color = ColorSequence.new(Color3.fromHex("#00d4ff"), Color3.fromHex("#7b2fff")),
    },
    Topbar = { Height = 42, ButtonsType = "Mac" },
})

Window:Tag({ Title = "Lite", Icon = "settings", Color = Color3.fromHex("#1c1c1c"), Border = true })

local ToolsSection = Window:Section({ Title = "Ferramentas" })

local PlayerTab = ToolsSection:Tab({ Title = "Jogador", Icon = "user", Border = false })

PlayerTab:Toggle({
    Title = "Velocidade",
    Desc = "Aumenta a velocidade de caminhada. Só afeta seu cliente.",
    Value = false,
    Callback = function(v)
        State.SpeedEnabled = v
        if not v then SetSpeed(16) end
    end,
})
PlayerTab:Space()
PlayerTab:Slider({
    Title = "Velocidade de Caminhada",
    Step = 1, Value = { Min = 16, Max = 500, Default = 100 },
    Callback = function(v) State.SpeedValue = v end,
})
PlayerTab:Space()
PlayerTab:Toggle({
    Title = "Voar",
    Desc = "Voe pelo mapa. WASD para mover, Espaço sobe, Ctrl desce.",
    Value = false,
    Callback = function(v)
        State.FlyEnabled = v
        if v then StartFly() else StopFly() end
    end,
})
PlayerTab:Space()
PlayerTab:Slider({
    Title = "Velocidade de Voo",
    Step = 5, Value = { Min = 10, Max = 500, Default = 80 },
    Callback = function(v) State.FlySpeed = v end,
})
PlayerTab:Space()
PlayerTab:Toggle({
    Title = "Atravessar Paredes", Desc = "Desativa colisão do personagem com objetos.", Value = false,
    Callback = function(v) State.NoclipEnabled = v end,
})
PlayerTab:Space()
PlayerTab:Toggle({
    Title = "Pulo Infinito", Desc = "Permite pular várias vezes no ar.", Value = false,
    Callback = function(v) State.InfJumpEnabled = v end,
})

PlayerTab:Space()

local function GetPlayerList()
    local t = {}
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LocalPlayer then table.insert(t, p.Name) end
    end
    return t
end

PlayerTab:Dropdown({
    Title = "Teleportar para Jogador",
    Values = GetPlayerList(),
    Callback = function(v) TeleportToPlayer(v) end,
})

PlayerTab:Space()

PlayerTab:Button({
    Title = "Teleportar para Minha Jangada",
    Desc = "Localiza sua Fogueira e te teleporta para ela.",
    Icon = "home",
    Color = Color3.fromHex("#30ff6a"),
    Callback = function()
        local cf = GetRaftPosition()
        if cf then
            TeleportTo(cf)
            Notify("Teleporte", "Teleportado para sua jangada!")
        else
            Notify("Teleporte", "Jangada não encontrada — você está no mar?")
        end
    end,
})

PlayerTab:Space()

PlayerTab:Button({
    Title = "Teleportar para Spawn",
    Icon = "map-pin",
    Callback = function()
        local sp = Workspace:FindFirstChild("SpawnLocation")
        if sp then TeleportTo(sp.CFrame + Vector3.new(0, 5, 0)) end
        Notify("Teleporte", "Teleportado para o spawn")
    end,
})

PlayerTab:Space()

-- ============================================================
-- SLOTS DE POSIÇÃO
-- ============================================================

PlayerTab:Label({ Title = "── Posições Salvas ──" })
PlayerTab:Space()

PlayerTab:Input({
    Title = "Nome para o Próximo Slot",
    Desc = "Digite um nome antes de salvar. Se deixar vazio usa o nome padrão do slot.",
    Placeholder = "Ex: Base, Ilha Sul, Boss...",
    Callback = function(v) State.PendingSlotName = v end,
})
PlayerTab:Space()

PlayerTab:Dropdown({
    Title = "Slot Selecionado",
    Desc = "Escolha qual slot usar para salvar ou teleportar.",
    Values = { "Slot 1", "Slot 2", "Slot 3", "Slot 4", "Slot 5" },
    Value = "Slot 1",
    Callback = function(v)
        local idx = tonumber(v:match("%d+"))
        if idx then State.ActiveSlotIndex = idx end
    end,
})
PlayerTab:Space()

PlayerTab:Button({
    Title = "Salvar Posição Atual",
    Desc = "Grava sua posição no slot selecionado. Use o campo de nome acima para identificar.",
    Icon = "bookmark",
    Color = Color3.fromHex("#30ff6a"),
    Callback = function()
        SavePositionSlot(State.ActiveSlotIndex)
    end,
})
PlayerTab:Space()

PlayerTab:Button({
    Title = "Teleportar para Slot",
    Desc = "Vai até a posição salva no slot selecionado.",
    Icon = "navigation",
    Callback = function()
        TeleportToSlot(State.ActiveSlotIndex)
    end,
})
PlayerTab:Space()

PlayerTab:Button({
    Title = "Ver Posição do Slot",
    Desc = "Mostra o nome e coordenadas do slot selecionado.",
    Icon = "info",
    Callback = function()
        local label = GetSlotLabel(State.ActiveSlotIndex)
        Notify("Slot " .. State.ActiveSlotIndex, label)
    end,
})
PlayerTab:Space()

PlayerTab:Button({
    Title = "Apagar Slot",
    Desc = "Limpa o slot selecionado para poder salvar outra posição no lugar.",
    Icon = "trash-2",
    Color = Color3.fromHex("#ff4830"),
    Callback = function()
        DeletePositionSlot(State.ActiveSlotIndex)
    end,
})

PlayerTab:Space()

-- ============================================================
-- TP POR COORDENADAS
-- ============================================================

PlayerTab:Label({ Title = "── Teleporte por Coordenadas ──" })
PlayerTab:Space()

PlayerTab:Button({
    Title = "Capturar X/Z Atual",
    Desc = "Copia sua posição atual para os campos abaixo.",
    Icon = "crosshair",
    Color = Color3.fromHex("#00d4ff"),
    Callback = function()
        local x, z = CaptureCurrentCoords()
        -- feedback visual com os valores capturados
        if x and z then
            Notify("Coordenadas", "X=" .. x .. "  Z=" .. z .. " — preenchido abaixo")
        end
    end,
})
PlayerTab:Space()

PlayerTab:Input({
    Title = "Coordenada X",
    Placeholder = "Ex: 150",
    Callback = function(v) State.TPCoordX = v end,
})
PlayerTab:Space()

PlayerTab:Input({
    Title = "Coordenada Z",
    Placeholder = "Ex: -300",
    Callback = function(v) State.TPCoordZ = v end,
})
PlayerTab:Space()

PlayerTab:Button({
    Title = "Teleportar para X/Z",
    Desc = "Teleporta para as coordenadas digitadas acima. Mantém a altura atual.",
    Icon = "map-pin",
    Color = Color3.fromHex("#7b2fff"),
    Callback = function()
        TeleportToCoords()
    end,
})

PlayerTab:Space()

-- Combat controls

PlayerTab:Toggle({
    Title = "Modo Deus",
    Desc = "Trava a vida no máximo e bloqueia o estado de morte.",
    Value = false,
    Callback = function(v)
        if v then StartGodMode() else StopGodMode() end
    end,
})
PlayerTab:Space()
PlayerTab:Toggle({
    Title = "Munição Infinita",
    Desc = "Reabastece a munição das armas automaticamente. Não afeta ferramentas de pesca.",
    Value = false,
    Callback = function(v)
        State.InfAmmoEnabled = v
        if v then
            PatchAllAmmoTools()
            task.spawn(InfiniteAmmoLoop)
        end
    end,
})
PlayerTab:Space()

-- ============================================================
-- KILL AURA UI
-- ============================================================

PlayerTab:Keybind({
    Title = "Kill Aura — Tecla",
    Desc = "Clique e pressione uma tecla para redefinir o atalho.",
    Value = "R",
    Callback = function(v)
        local ok, key = pcall(function() return Enum.KeyCode[v] end)
        if ok and key then
            State.AuraKey = key
            Notify("Kill Aura", "Tecla alterada para: " .. v)
        end
    end,
})
PlayerTab:Space()
PlayerTab:Toggle({
    Title = "Modo Contínuo",
    Desc = "OFF = dispara por 5s e para  |  ON = tecla liga e desliga a aura.",
    Value = false,
    Callback = function(v)
        State.AuraPersistent = v
        if not v and State.AuraActive then
            State.AuraActive = false
            Notify("Kill Aura", "Modo contínuo desativado — aura parada")
        end
    end,
})
PlayerTab:Space()
PlayerTab:Button({
    Title = "Kill Aura",
    Desc = "Ativa a aura. Também pode usar a tecla configurada acima.",
    Icon = "zap",
    Callback = function()
        ToggleAura()
    end,
})

local ESPTab = ToolsSection:Tab({ Title = "ESP", Icon = "eye", Border = false })

ESPTab:Toggle({
    Title = "ESP de Jogadores", Desc = "Destaca todos os jogadores no mapa.", Value = false,
    Callback = function(v) State.PlayerESPEnabled = v; if v then StartESPUpdater() end; RefreshESP() end,
})
ESPTab:Space()
ESPTab:Dropdown({
    Title = "Filtro de Baús", Values = CHEST_ESP_FILTERS, Value = "All",
    Callback = function(v)
        State.SelectedChestESP = v or "All"
        if State.ChestESPEnabled then StartESPUpdater(); UpdateESP() end
    end,
})
ESPTab:Space()
ESPTab:Toggle({
    Title = "ESP de Baús", Desc = "Destaca o tipo de baú selecionado no filtro acima.", Value = false,
    Callback = function(v) State.ChestESPEnabled = v; if v then StartESPUpdater() end; RefreshESP() end,
})
ESPTab:Space()
ESPTab:Dropdown({
    Title = "Filtro de Inimigos", Values = ENEMY_ESP_FILTERS, Value = "All",
    Callback = function(v)
        State.SelectedEnemyESP = v or "All"
        if State.EnemyESPEnabled then StartESPUpdater(); UpdateESP() end
    end,
})
ESPTab:Space()
ESPTab:Toggle({
    Title = "ESP de Inimigos", Desc = "Destaca o tipo de inimigo selecionado no filtro acima.", Value = false,
    Callback = function(v) State.EnemyESPEnabled = v; if v then StartESPUpdater() end; RefreshESP() end,
})
ESPTab:Space()
ESPTab:Toggle({
    Title = "ESP de Sobreviventes",
    Desc = "Destaca próximos | Mostra distância quando fora do alcance de carregamento.",
    Value = false,
    Callback = function(v) State.SurvivorESPEnabled = v; if v then StartESPUpdater() end; RefreshESP() end,
})
ESPTab:Space()
ESPTab:Toggle({
    Title = "Luz Total", Desc = "Remove escuridão, névoa e sombras do mapa.", Value = false,
    Callback = function(v)
        State.FullbrightEnabled = v
        if v then EnableFullbright() else DisableFullbright() end
    end,
})

local AutoTab = ToolsSection:Tab({ Title = "Auto", Icon = "bot", Border = false })

AutoTab:Toggle({
    Title = "Matar Inimigos Automaticamente",
    Desc = "Teleporta até o inimigo mais próximo e usa a ferramenta equipada. Nunca ataca NPCs amigáveis.",
    Value = false,
    Callback = function(v)
        State.AutoFarmEnabled = v
        if v and not State.AutoFarmRunning then
            task.spawn(AutoFarmLoop)
        end
    end,
})
AutoTab:Space()
AutoTab:Toggle({
    Title = "Coletar Baús Automaticamente",
    Desc = "Teleporta até baús e ativa o ProximityPrompt deles. Para imediatamente ao desligar. Atalho rápido: tecla B.",
    Value = false,
    Callback = function(v)
        State.AutoChestEnabled = v
        if v and not State.AutoChestRunning then
            task.spawn(AutoChestLoop)
        end
    end,
})
AutoTab:Space()
AutoTab:Toggle({
    Title = "Comer Automaticamente",
    Desc = "Usa comida da mochila quando a vida cair abaixo de 70%.",
    Value = false,
    Callback = function(v)
        State.AutoEatEnabled = v
        if v and not State.AutoEatRunning then
            task.spawn(AutoEatLoop)
        end
    end,
})
AutoTab:Space()
AutoTab:Toggle({
    Title = "Anti-AFK",
    Desc = "Evita kick por inatividade e envia sinal ao servidor a cada 60s.",
    Value = false,
    Callback = function(v)
        State.AntiAFKEnabled = v
        if v then
            StartAntiAFK()
            task.spawn(function()
                local lastErr = nil
                while State.AntiAFKEnabled do
                    local ok, err = SafeFireServer("IMAFK")
                    if not ok and err ~= lastErr then
                        lastErr = err
                        Notify("AFK Erro", err)
                    elseif ok then
                        lastErr = nil
                    end
                    task.wait(60)
                end
            end)
        else StopAntiAFK() end
    end,
})

local SystemTab = ToolsSection:Tab({ Title = "Sistema", Icon = "settings", Border = false })

SystemTab:Button({
    Title = "Mostrar Chave de Rede", Icon = "key",
    Desc = "Calcula a chave de autenticação atual usada pelo servidor para validar requisições.",
    Callback = function()
        local ok, err = pcall(function()
            local bootstrap = nil
            for _, v in pairs(game:GetDescendants()) do
                if v.Name == "NetworkBootstrap" and v:IsA("LocalScript") then bootstrap = v; break end
            end
            if bootstrap then
                local m = bootstrap:GetAttribute("Mult") or 1
                local d = bootstrap:GetAttribute("Div") or 1
                local o = bootstrap:GetAttribute("Off") or 1
                local sa = Workspace:FindFirstChild("ServerAge")
                local age = sa and sa.Value or 0
                local key = math.floor(((age + o) * m / d) ^ 0.75425 * 1000)
                Notify("Rede", ("Chave=%d  Mult=%s Div=%s Off=%s"):format(key, tostring(m), tostring(d), tostring(o)))
            else
                Notify("Erro de Rede", "NetworkBootstrap não encontrado")
            end
        end)
        if not ok then Notify("Erro de Rede", tostring(err)) end
    end,
})
SystemTab:Space()
SystemTab:Button({
    Title = "Reenviar DialTone", Icon = "phone",
    Desc = "Reenvia o sinal de handshake ao servidor. Útil para testar se a conexão está ativa.",
    Callback = function()
        local allowed, waitErr = CanFireNetworkAction()
        if not allowed then Notify("Rede", waitErr); return end

        local ok, err = SafeFireServer("DialTone", os.time(), "PC")
        NotifyNetworkResult("DialTone", ok, err)
    end,
})
SystemTab:Space()
SystemTab:Input({
    Title = "Nome do Remote", Placeholder = "Ex: GrindItem, PickupTool...",
    Callback = function(v) State.CustomRemoteName = v end,
})
SystemTab:Space()
SystemTab:Input({
    Title = "Argumento", Placeholder = "Argumento opcional...",
    Callback = function(v) State.CustomRemoteArg = v end,
})
SystemTab:Space()
SystemTab:Button({
    Title = "Disparar Remote", Icon = "send", Color = Color3.fromHex("#ff4830"),
    Desc = "Envia o remote com o nome e argumento acima. Use após descobrir remotes pela aba Debug.",
    Callback = function()
        if State.CustomRemoteName and State.CustomRemoteName ~= "" then
            local allowed, waitErr = CanFireNetworkAction()
            if not allowed then Notify("Rede", waitErr); return end

            local ok, err = SafeFireServer(State.CustomRemoteName, State.CustomRemoteArg or nil)
            NotifyNetworkResult(State.CustomRemoteName, ok, err)
        else
            Notify("Erro de Rede", "Nome do remote está vazio")
        end
    end,
})

-- Settings controls

SystemTab:Keybind({
    Title = "Tecla para Abrir/Fechar UI", Value = "RightShift",
    Callback = function(v) pcall(function() Window:SetToggleKey(Enum.KeyCode[v]) end) end,
})
SystemTab:Space()
SystemTab:Button({
    Title = "Fechar e Destruir UI", Icon = "x", Color = Color3.fromHex("#ff4830"),
    Desc = "Desativa tudo, limpa o ESP, restaura o jogo e remove a interface.",
    Callback = function()
        State.SpeedEnabled = false; State.FlyEnabled = false
        State.NoclipEnabled = false; State.GodModeEnabled = false
        State.AutoFarmEnabled = false; State.AutoChestEnabled = false
        State.AutoEatEnabled = false; State.AntiAFKEnabled = false
        State.PlayerESPEnabled = false; State.ChestESPEnabled = false
        State.EnemyESPEnabled = false; State.SurvivorESPEnabled = false
        State.InfAmmoEnabled = false
        State.AuraActive = false; State.RemoteLoggerEnabled = false
        State.RemotePanelVisible = false
        State.ScriptRunning = false
        StopFly(); StopGodMode(); StopAntiAFK(); ClearESP(); SetSpeed(16)
        StopRemoteLogger(); DestroyRemotePanel()
        DisconnectAllConnections()
        if State.FullbrightEnabled then DisableFullbright() end
        if espFolder then espFolder:Destroy(); espFolder = nil end
        Window:Destroy()
    end,
})

-- ============================================================
-- ABA DEBUG
-- ============================================================

local DebugTab = ToolsSection:Tab({ Title = "Debug", Icon = "terminal", Border = false })

DebugTab:Toggle({
    Title = "Capturador de Remotes",
    Desc = "Liga/desliga a captura de todos os FireServer e InvokeServer. Ative, faça uma ação no jogo (ex: use o triturador, corte árvore), depois salve o log para ver o que foi disparado.",
    Value = false,
    Callback = function(v)
        State.RemoteLoggerEnabled = v
        if v then
            StartRemoteLogger()
            Notify("Logger", "Captura de remotes ATIVADA")
        else
            Notify("Logger", "Captura DESATIVADA — " .. #RemoteLog .. " linha(s) registradas")
        end
    end,
})
DebugTab:Space()
DebugTab:Toggle({
    Title = "Painel Flutuante de Remotes",
    Desc = "Mostra uma janela flutuante com as últimas 20 linhas capturadas em tempo real. Arraste pelo cabeçalho para mover.",
    Value = false,
    Callback = function(v)
        State.RemotePanelVisible = v
        if v then
            CreateRemotePanel()
            Notify("Painel", "Painel de remotes aberto")
        else
            DestroyRemotePanel()
            Notify("Painel", "Painel de remotes fechado")
        end
    end,
})
DebugTab:Space()
DebugTab:Button({
    Title = "Salvar Log em Arquivo",
    Desc = "Grava tudo capturado no arquivo remote_log.txt na pasta do executor. Abra com qualquer editor de texto e me envie o conteúdo.",
    Icon = "save",
    Color = Color3.fromHex("#00d4ff"),
    Callback = function() SaveLog() end,
})
DebugTab:Space()
DebugTab:Button({
    Title = "Limpar Log",
    Desc = "Apaga todas as linhas da memória. Use antes de fazer uma ação específica para ter uma captura limpa e fácil de ler.",
    Icon = "trash-2",
    Callback = function() ClearLog() end,
})
DebugTab:Space()
DebugTab:Label({ Title = "── Inspeção de Dados ──" })
DebugTab:Space()
DebugTab:Button({
    Title = "Listar Tools do Inventário",
    Desc = "Imprime no log todas as tools da mochila e equipadas, com atributos, valores internos e remotes de cada uma. Use enquanto estiver segurando uma arma rara para inspecioná-la.",
    Icon = "package",
    Callback = function() DumpInventoryTools() end,
})
DebugTab:Space()
DebugTab:Button({
    Title = "Listar Valores do Jogador",
    Desc = "Imprime no log todos os contadores do servidor no seu personagem — madeira, ferro, gosma verde e qualquer outro recurso armazenado como IntValue ou atributo.",
    Icon = "database",
    Callback = function() DumpPlayerValues() end,
})
DebugTab:Space()
DebugTab:Button({
    Title = "Listar Remotes do Jogo",
    Desc = "Varre o ReplicatedStorage e lista todos os RemoteEvents e RemoteFunctions disponíveis. Use para descobrir quais remotes o servidor expõe para o cliente.",
    Icon = "radio",
    Callback = function() DumpRemotes() end,
})
DebugTab:Space()
DebugTab:Button({
    Title = "Listar Estrutura do Workspace",
    Desc = "Mostra os dois primeiros níveis do Workspace — útil para descobrir onde ficam as pastas de inimigos, baús, ilhas e outros objetos importantes do mapa.",
    Icon = "layers",
    Callback = function() DumpWorkspaceStructure() end,
})

Notify("Ferramentas de Teste", "Carregado — Kill Aura: tecla R (configurável)")
