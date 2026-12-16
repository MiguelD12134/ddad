local a = game:GetService("Players")
local b = game:GetService("RunService")
local c = game:GetService("ReplicatedStorage")
local d = game:GetService("UserInputService")
local e = game:GetService("CollectionService")
local f = game:GetService("VirtualUser")
local g = game:GetService("StarterGui")

if not game:IsLoaded() then game.Loaded:Wait() end

local h = a.LocalPlayer
while not h do
    task.wait()
    h = a.LocalPlayer
end
local i = (gethui and gethui()) or game:FindFirstChild("CoreGui") or h:WaitForChild("PlayerGui")

do
    local j = (getgenv and getgenv()) or _G
    if j.__alCleanup then pcall(j.__alCleanup) end
    if j.__prCleanup then pcall(j.__prCleanup) end
end

local k = c:WaitForChild("Remotes")

local l = {
    autoFarmLevel = true,
    autoQuest = true,
    autoBoss = false,
    autoChest = true,
    weaponStyle = "Melee",
    autoBuso = true,
    autoKen = true,
    antiAfk = true,
}

local toastFn = nil

local function m(title, body, duration, glyph)
    if toastFn then
        pcall(toastFn, title, body, duration, glyph)
        return
    end
    pcall(function()
        g:SetCore("SendNotification", {
            Title = tostring(title),
            Text = tostring(body),
            Duration = duration or 3,
        })
    end)
end

local q, r = nil, nil
do
    local s = c:FindFirstChild("Modules")
    local function t(u, v)
        local y, z = pcall(function()
            local w = s and s:FindFirstChild(u)
            local x = w and require(w)
            return x and x[v] or nil
        end)
        return (y and type(z) == "table") and z or nil
    end
    q = t("SwordData", "Swords")
    r = t("GunsData", "Guns")
end

local aa = nil
do
    local ad, ae = pcall(function()
        local ab = c:FindFirstChild("Modules")
        local ac = ab and ab:FindFirstChild("Quests")
        return ac and require(ac) or nil
    end)
    if ad and type(ae) == "table" then aa = ae end
end

local af = {
    { table = "BanditQuest1", num = 1, req = 0, mob = "Bandit", boss = false, island = "Bandit" },
    { table = "JungleQuest", num = 1, req = 10, mob = "Monkey", boss = false, island = "Jungle" },
    { table = "JungleQuest", num = 2, req = 15, mob = "Gorilla", boss = false, island = "Jungle" },
    { table = "JungleQuest", num = 3, req = 20, mob = "The Gorilla King", boss = true, island = "Jungle" },
    { table = "BuggyQuest1", num = 1, req = 30, mob = "Pirate", boss = false, island = "Pirate" },
    { table = "BuggyQuest1", num = 2, req = 40, mob = "Brute", boss = false, island = "Pirate" },
    { table = "BuggyQuest1", num = 3, req = 55, mob = "Bobby", boss = true, island = "Pirate" },
    { table = "DesertQuest", num = 1, req = 60, mob = "Desert Bandit", boss = false, island = "Desert" },
    { table = "DesertQuest", num = 2, req = 75, mob = "Desert Officer", boss = false, island = "Desert" },
    { table = "SnowQuest", num = 1, req = 90, mob = "Snow Bandit", boss = false, island = "Snow" },
    { table = "SnowQuest", num = 2, req = 100, mob = "Snowman", boss = false, island = "Snow" },
    { table = "SnowQuest", num = 3, req = 105, mob = "Yeti", boss = true, island = "Snow" },
    { table = "MarineQuest2", num = 1, req = 120, mob = "Chief Petty Officer", boss = false, island = "Marine" },
    { table = "MarineQuest2", num = 2, req = 130, mob = "Vice Admiral", boss = true, island = "Marine" },
    { table = "SkyQuest", num = 1, req = 150, mob = "Sky Bandit", boss = false, island = "Sky1" },
    { table = "SkyQuest", num = 2, req = 175, mob = "Dark Master", boss = false, island = "Sky1" },
    { table = "ImpelQuest", num = 1, req = 200, mob = "Warden", boss = true, island = "Sky1" },
    { table = "ImpelQuest", num = 2, req = 225, mob = "Chief Warden", boss = true, island = "Sky1" },
    { table = "ImpelQuest", num = 3, req = 250, mob = "Flamingo", boss = true, island = "Colosseum" },
    { table = "ColosseumQuest", num = 1, req = 250, mob = "Toga Warrior", boss = false, island = "Colosseum" },
    { table = "ColosseumQuest", num = 2, req = 275, mob = "Gladiator", boss = false, island = "Colosseum" },
    { table = "MagmaQuest", num = 1, req = 300, mob = "Military Soldier", boss = false, island = "Magma" },
    { table = "MagmaQuest", num = 2, req = 325, mob = "Military Spy", boss = false, island = "Magma" },
    { table = "MagmaQuest", num = 3, req = 350, mob = "Magma Admiral", boss = true, island = "Magma" },
    { table = "FishmanQuest", num = 1, req = 375, mob = "Fishman Warrior", boss = false, island = "Fishman" },
    { table = "FishmanQuest", num = 2, req = 400, mob = "Fishman Commando", boss = false, island = "Fishman" },
    { table = "FishmanQuest", num = 3, req = 425, mob = "Fishman Lord", boss = true, island = "Fishman" },
    { table = "SkyExp1Quest", num = 1, req = 450, mob = "God's Guard", boss = false, island = "Sky2" },
    { table = "SkyExp1Quest", num = 2, req = 475, mob = "Shanda", boss = false, island = "Sky2" },
    { table = "SkyExp1Quest", num = 3, req = 500, mob = "Wysper", boss = true, island = "Sky2" },
    { table = "SkyExp2Quest", num = 1, req = 525, mob = "Royal Squad", boss = false, island = "Sky3" },
    { table = "SkyExp2Quest", num = 2, req = 550, mob = "Royal Soldier", boss = false, island = "Sky3" },
    { table = "SkyExp2Quest", num = 3, req = 575, mob = "Thunder God", boss = true, island = "Sky3" },
    { table = "FountainQuest", num = 1, req = 625, mob = "Galley Pirate", boss = false, island = "Fountain" },
    { table = "FountainQuest", num = 2, req = 650, mob = "Galley Captain", boss = false, island = "Fountain" },
    { table = "FountainQuest", num = 3, req = 675, mob = "Cyborg", boss = true, island = "Fountain" },
    { table = "Area1Quest", num = 1, req = 700, mob = "Raider", boss = false, island = "Kingdom of Rose" },
    { table = "Area1Quest", num = 2, req = 725, mob = "Mercenary", boss = false, island = "Kingdom of Rose" },
    { table = "Area1Quest", num = 3, req = 750, mob = "Diamond", boss = true, island = "Kingdom of Rose" },
    { table = "Area2Quest", num = 1, req = 775, mob = "Swan Pirate", boss = false, island = "Kingdom of Rose" },
    { table = "Area2Quest", num = 2, req = 800, mob = "Factory Staff", boss = false, island = "Kingdom of Rose" },
    { table = "Area2Quest", num = 3, req = 850, mob = "Jeremy", boss = true, island = "Kingdom of Rose" },
    { table = "MarineQuest3", num = 1, req = 875, mob = "Marine Lieutenant", boss = false, island = "Green Zone" },
    { table = "MarineQuest3", num = 2, req = 900, mob = "Marine Captain", boss = false, island = "Green Zone" },
    { table = "MarineQuest3", num = 3, req = 925, mob = "Orbitus", boss = true, island = "Green Zone" },
    { table = "ZombieQuest", num = 1, req = 950, mob = "Zombie", boss = false, island = "Graveyard" },
    { table = "ZombieQuest", num = 2, req = 975, mob = "Vampire", boss = false, island = "Graveyard" },
    { table = "SnowMountainQuest", num = 1, req = 1000, mob = "Snow Trooper", boss = false, island = "Snow Mountain" },
    { table = "SnowMountainQuest", num = 2, req = 1050, mob = "Winter Warrior", boss = false, island = "Snow Mountain" },
    { table = "IceSideQuest", num = 1, req = 1100, mob = "Lab Subordinate", boss = false, island = "Hot and Cold" },
    { table = "IceSideQuest", num = 2, req = 1125, mob = "Horned Warrior", boss = false, island = "Hot and Cold" },
    { table = "IceSideQuest", num = 3, req = 1150, mob = "Smoke Admiral", boss = true, island = "Hot and Cold" },
    { table = "FireSideQuest", num = 1, req = 1175, mob = "Magma Ninja", boss = false, island = "Hot and Cold" },
    { table = "FireSideQuest", num = 2, req = 1200, mob = "Lava Pirate", boss = false, island = "Hot and Cold" },
    { table = "ShipQuest1", num = 1, req = 1250, mob = "Ship Deckhand", boss = false, island = "Cursed Ship" },
    { table = "ShipQuest1", num = 2, req = 1275, mob = "Ship Engineer", boss = false, island = "Cursed Ship" },
    { table = "ShipQuest2", num = 1, req = 1300, mob = "Ship Steward", boss = false, island = "Cursed Ship" },
    { table = "ShipQuest2", num = 2, req = 1325, mob = "Ship Officer", boss = false, island = "Cursed Ship" },
    { table = "FrostQuest", num = 1, req = 1350, mob = "Arctic Warrior", boss = false, island = "Ice Castle" },
    { table = "FrostQuest", num = 2, req = 1375, mob = "Snow Lurker", boss = false, island = "Ice Castle" },
    { table = "FrostQuest", num = 3, req = 1400, mob = "Awakened Ice Admiral", boss = true, island = "Ice Castle" },
    { table = "ForgottenQuest", num = 1, req = 1425, mob = "Sea Soldier", boss = false, island = "Forgotten Island" },
    { table = "ForgottenQuest", num = 2, req = 1450, mob = "Water Fighter", boss = false, island = "Forgotten Island" },
    { table = "ForgottenQuest", num = 3, req = 1475, mob = "Tide Keeper", boss = true, island = "Forgotten Island" },
    { table = nil, num = 0, req = 700, mob = "Ice Admiral", boss = true, island = "Ice" },
    { table = nil, num = 0, req = 200, mob = "Saber Expert", boss = true, island = "Jungle" },
    { table = nil, num = 0, req = 50, mob = "The Saw", boss = true, island = "Town" },
}

local ag = {}
local bossPriority = {}
for ah, ai in ipairs(af) do
    if ai.boss then
        ag[ai.mob] = ai
        if ai.req <= 750 then
            table.insert(bossPriority, { entry = ai, order = ah })
        end
    end
end

table.sort(bossPriority, function(left, right)
    if left.entry.req == right.entry.req then
        return left.order < right.order
    end
    return left.entry.req > right.entry.req
end)

local aj = {
    alive = true,
    statusText = "Idle",
    attackMode = "-",
    level = (h:FindFirstChild("Data") and h.Data:FindFirstChild("Level") and tonumber(h.Data.Level.Value)) or 1,
    statsCache = nil,
    lastStatsQuery = 0,
    savedCol = {},
    spawnCache = {},
    spawnExistsCache = {},
    lastWorldName = "",
    dressProg = nil,
    dressUnlocked = nil,
    lastDressQuery = 0,
    dressActionBusy = false,
    lastDressAct = 0,
    badMobs = {},
    badQuests = {},
    questBusy = false,
    questSyncPending = false,
    conns = {},
}

local function ak() return l.autoBuso and (l.autoFarmLevel or l.autoBoss) and aj.alive end
local function al() return l.autoKen and (l.autoFarmLevel or l.autoBoss) and aj.alive end

local function am(an)
    if type(an) ~= "string" then return "" end
    local ao = an:gsub("%s*%[Lv%.%s*%d+%]%s*", ""):gsub("%s*%[Boss%]%s*", "")
    return (ao:gsub("^%s+", ""):gsub("%s+$", ""))
end

local function ap(aq)
    local ar = os.clock()
    if not aq and (ar - aj.lastStatsQuery) < 1.2 and aj.statsCache then
        return aj.statsCache
    end
    aj.lastStatsQuery = ar
    local as = k:FindFirstChild("CommF_")
    if as then
        local at, au = pcall(function() return as:InvokeServer("RequestStats") end)
        if at and type(au) == "table" then
            aj.statsCache = au
            aj.level = tonumber(au.Level) or aj.level
            return au
        end
    end
    local av = h:FindFirstChild("PlayerGui") and h.PlayerGui:FindFirstChild("Main")
    local aw = av and av:FindFirstChild("Level")
    if aw and type(aw.Text) == "string" then
        local ax = tonumber(aw.Text:match("(%d+)"))
        if ax then aj.level = ax end
    end
    return aj.statsCache
end

local function ay()
    local az = c:FindFirstChild("CurrentWorld")
    return (az and az.Value) or "Main"
end

local function ba(bb)
    local bc = ay()
    if bc ~= aj.lastWorldName then
        table.clear(aj.spawnExistsCache)
        table.clear(aj.spawnCache)
        aj.lastWorldName = bc
    end
    if aj.spawnExistsCache[bb] ~= nil then
        return aj.spawnExistsCache[bb]
    end
    local bd = workspace:FindFirstChild("_WorldOrigin")
    local be = bd and bd:FindFirstChild("EnemySpawns")
    if not be or #be:GetChildren() == 0 then
        return true
    end
    local bf = false
    for bg, bh in ipairs(be:GetChildren()) do
        if am(bh.Name) == bb then
            bf = true
            break
        end
    end
    if not bf then
        local bi = workspace:FindFirstChild("Enemies")
        if bi then
            for bj, bk in ipairs(bi:GetChildren()) do
                if bk:IsA("Model") and am(bk.Name) == bb then
                    bf = true
                    break
                end
            end
        end
    end
    aj.spawnExistsCache[bb] = bf
    return bf
end

local function bl(bm)
    local bn = os.clock()
    local bo = nil
    local bp = af[1]
    for bq, br in ipairs(af) do
        if bm >= br.req and not br.boss then
            local bs = (not aa) or (aa[br.table] and aa[br.table][br.num] ~= nil)
            if bs and ba(br.mob) then
                bp = br
                local bt = br.table .. "_" .. tostring(br.num)
                if not (aj.badQuests[bt] and aj.badQuests[bt] > bn) then
                    bo = br
                end
            end
        end
    end
    return bo or bp
end

local function bu()
    local bv = h:FindFirstChild("PlayerGui") and h.PlayerGui:FindFirstChild("Main")
    local bw = bv and bv:FindFirstChild("Quest")
    if not (bw and bw.Visible) then return nil, nil end
    local bx = bw:FindFirstChild("Container")
    local by = bx and bx:FindFirstChild("QuestTitle")
    local bz = by and by:FindFirstChild("Title")
    local ca = bz and bz.Text or ""
    if ca == "" then return true, nil end
    local cb = ca:match("^Defeat%s+%d+%s+(.+)%s+%(") or ca:match("^Defeat%s+(.+)%s+%(")
    if cb then
        cb = cb:gsub("%s+$", "")
        if cb:sub(-1) == "s" and cb ~= "Boss" then
            local cc = workspace:FindFirstChild("Enemies")
            local cd = false
            if cc then
                for ce, cf in ipairs(cc:GetChildren()) do
                    if am(cf.Name) == cb then cd = true break end
                end
            end
            if not cd then
                cb = cb:sub(1, -2)
            end
        end
    end
    return true, cb
end

local function cg(ch)
    if not ch then return false end
    local ci = k:FindFirstChild("QuestRequest")
    if not ci then return false end
    local cj, ck = pcall(function()
        return ci:InvokeServer("StartQuest", { Table = ch.table, Number = ch.num })
    end)
    return cj and ck == "Accepted"
end

local function cl(cm)
    if aj.spawnCache[cm] then
        return aj.spawnCache[cm]
    end
    local cn = workspace:FindFirstChild("_WorldOrigin")
    local co = cn and cn:FindFirstChild("EnemySpawns")
    if co then
        local cp = {}
        for cq, cr in ipairs(co:GetChildren()) do
            if am(cr.Name) == cm then
                local cs
                if cr:IsA("BasePart") then
                    cs = cr.Position
                elseif cr:IsA("Model") then
                    local ct, cu = pcall(cr.GetBoundingBox, cr)
                    if ct then cs = cu.Position end
                end
                if cs then
                    table.insert(cp, cs)
                end
            end
        end
        if #cp > 0 then
            local cv = Vector3.zero
            for cw, cx in ipairs(cp) do cv = cv + cx end
            local cy = cv / #cp
            aj.spawnCache[cm] = cy
            return cy
        end
    end
    return nil
end

local function cz(da)
    local db = workspace:FindFirstChild("Enemies")
    if not db then return nil end
    local dc = h.Character
    local dd = dc and dc:FindFirstChild("HumanoidRootPart")
    local de = dd and dd.Position or Vector3.zero
    local df = os.clock()
    local dg, dh = nil, math.huge
    local di, dj = nil, math.huge
    for dk, dl in ipairs(db:GetChildren()) do
        if dl:IsA("Model") and am(dl.Name) == da then
            local dm = dl:FindFirstChildOfClass("Humanoid")
            local dn = dl:FindFirstChild("HumanoidRootPart")
            if dm and dm.Health > 0 and dm:GetState() ~= Enum.HumanoidStateType.Dead and dn and dn.Position.Y > -500 then
                local dp = (dn.Position - de).Magnitude
                if aj.badMobs[dl] and aj.badMobs[dl] > df then
                    if dp < dj then
                        dj = dp
                        di = dl
                    end
                elseif dp < dh then
                    dh = dp
                    dg = dl
                end
            end
        end
    end
    if dg then return dg, dh end
    if di then
        table.clear(aj.badMobs)
        return di, dj
    end
    return nil, math.huge
end

local function dq(dr, ds)
    if not dr then return end
    if ds then
        for dt, du in ipairs(dr:GetDescendants()) do
            if du:IsA("BasePart") then
                if aj.savedCol[du] == nil then
                    aj.savedCol[du] = du.CanCollide
                end
                du.CanCollide = false
            end
        end
    else
        for dv, dw in pairs(aj.savedCol) do
            if dv and dv.Parent then
                pcall(function() dv.CanCollide = dw end)
            end
        end
        table.clear(aj.savedCol)
    end
end

local weaponTypeResolver = nil

local function normalizeWeaponCategory(value)
    if type(value) ~= "string" then return nil end

    local key = string.lower(value):gsub("[^%w]", "")
    if key == "melee" or key == "fightingstyle" or key == "fightingstyles"
        or key == "combat" or key == "fist" or key == "handtohand" then
        return "Melee"
    elseif key == "sword" or key == "swords" then
        return "Sword"
    elseif key == "gun" or key == "guns" or key == "firearm" or key == "firearms" then
        return "Gun"
    elseif key == "fruit" or key == "bloxfruit" or key == "devilfruit" then
        return "Blox Fruit"
    end

    return nil
end

local function dx(dy)
    if not dy then return nil end
    local backpack = h:FindFirstChild("Backpack")

    local function isPhysicalFruit(tool)
        return tool:GetAttribute("PhysicalFruit") == true
            or tool:GetAttribute("WorldFruit") == true
    end

    local function fallbackCategory(tool)
        local name = string.lower(tool.Name)

        if l.weaponStyle == "Melee" then
            return tool:FindFirstChild("CombatClient") ~= nil
                or tool:FindFirstChild("BlackLegClient") ~= nil
                or name == "combat"
                or name:find("black leg", 1, true) ~= nil
                or name:find("electric", 1, true) ~= nil
                or name:find("water kung", 1, true) ~= nil
                or name:find("dark step", 1, true) ~= nil
                or name:find("dragon", 1, true) ~= nil
                or name:find("superhuman", 1, true) ~= nil
                or name:find("death step", 1, true) ~= nil
                or name:find("sharkman", 1, true) ~= nil
                or name:find("godhuman", 1, true) ~= nil
                or name:find("sanguine", 1, true) ~= nil
        elseif l.weaponStyle == "Sword" then
            if q and q[tool.Name] ~= nil then return true end
            return name:find("katana", 1, true) ~= nil
                or name:find("cutlass", 1, true) ~= nil
                or name:find("blade", 1, true) ~= nil
                or name:find("sword", 1, true) ~= nil
                or name:find("saber", 1, true) ~= nil
                or name:find("bisento", 1, true) ~= nil
                or name:find("pole", 1, true) ~= nil
                or name:find("trident", 1, true) ~= nil
                or name:find("saw", 1, true) ~= nil
                or name:find("jitte", 1, true) ~= nil
                or name:find("pipe", 1, true) ~= nil
                or name:find("warden", 1, true) ~= nil
                or name:find("cane", 1, true) ~= nil
                or name:find("mace", 1, true) ~= nil
                or name:find("shisui", 1, true) ~= nil
                or name:find("yoru", 1, true) ~= nil
        elseif l.weaponStyle == "Gun" then
            if r and r[tool.Name] ~= nil then return true end
            return name:find("slingshot", 1, true) ~= nil
                or name:find("musket", 1, true) ~= nil
                or name:find("flintlock", 1, true) ~= nil
                or name:find("cannon", 1, true) ~= nil
                or name:find("rifle", 1, true) ~= nil
                or name:find("kabucha", 1, true) ~= nil
        elseif l.weaponStyle == "Blox Fruit" then
            return tool:FindFirstChild("SkillSetup") ~= nil
                or tool.Name:find("-", 1, true) ~= nil
        end

        return false
    end

    local function matchesSelectedCategory(tool)
        if not tool or not tool:IsA("Tool") or isPhysicalFruit(tool) then
            return false
        end

        -- Normalize category labels so equivalent game metadata is accepted.
        local category = normalizeWeaponCategory(tool:GetAttribute("WeaponType"))
        if not category and weaponTypeResolver then
            local ok, weaponType = pcall(weaponTypeResolver, tool)
            if ok then category = normalizeWeaponCategory(weaponType) end
        end

        -- A recognized metadata value is authoritative. Only use name/child
        -- heuristics when the game does not expose a recognized category.
        if category then
            return category == l.weaponStyle
        end

        return fallbackCategory(tool)
    end

    -- Keep the currently equipped tool only when it matches the selected tab.
    local equipped = dy:FindFirstChildOfClass("Tool")
    if matchesSelectedCategory(equipped) then
        return equipped
    end

    -- Otherwise equip the first matching item in the selected category.
    if backpack then
        local humanoid = dy:FindFirstChildOfClass("Humanoid")
        if not humanoid then return nil end

        for _, tool in ipairs(backpack:GetChildren()) do
            if matchesSelectedCategory(tool) then
                local ok = pcall(function() humanoid:EquipTool(tool) end)
                if ok and tool.Parent == dy then
                    return tool
                end
                -- EquipTool may not complete on this frame. The next heartbeat
                -- retries instead of sending an attack for a tool still in Backpack.
                return nil
            end
        end
    end

    -- Never switch to another category when the selected category is missing.
    return nil
end

local function ex(ey, ez)
    local fa = os.clock()
    local fb = workspace:FindFirstChild("Enemies")
    if not fb then return nil end
    local fc, fd = nil, nil
    for fe = #af, 1, -1 do
        local ff = af[fe]
        if ff.boss and ff.table and ey >= ff.req and (not ez or ff.island == ez) then
            for fg, fh in ipairs(fb:GetChildren()) do
                if fh:IsA("Model") and am(fh.Name) == ff.mob and not (aj.badMobs[fh] and aj.badMobs[fh] > fa) then
                    local fi = fh:FindFirstChildOfClass("Humanoid")
                    local fj = fh:FindFirstChild("HumanoidRootPart")
                    if fi and fi.Health > 0 and fi:GetState() ~= Enum.HumanoidStateType.Dead and fj and fj.Position.Y > -500 then
                        fc = ff
                        fd = fh
                        break
                    end
                end
            end
            if fc then break end
        end
    end
    return fc, fd
end

local fk = 0
local fl = 0
local fm = nil
local fn = 0

local function fo(fp)
    if not fp then return false end
    local fq = fp:GetAttribute("BusoVisualActive")
    if fq ~= nil then return fq == true end
    for fr, fs in ipairs(fp:GetChildren()) do
        if fs.Name:find("_BusoLayer", 1, true) then return true end
    end
    return false
end

local function ft(fu)
    local fv = h:FindFirstChild("HasBuso")
    local fw = h.Character
    if not (fv and fv.Value == true) then
        if fu then m("Buso Haki", "Not learned yet - buy Buso ($25,000) first", 3) end
        return false
    end
    if fw and not fo(fw) then
        local fx = os.clock()
        if fu or (fx - fk) >= 0.28 then
            fk = fx
            local fy = k:FindFirstChild("EquipBuso")
            if fy then pcall(function() fy:FireServer() end) end
        end
        if fu then m("Buso Haki", "Activated Buso Haki", 2) end
    elseif fu and fw then
        m("Buso Haki", "Buso Haki is already active", 2)
    end
    return true
end

local function fz(ga)
    if fm and type(fm) == "table" and rawget(fm, "player") == h then
        return fm
    end
    local gb = os.clock()
    if not ga and (gb - fn) < 0.4 then
        return nil
    end
    fn = gb
    if not getgc then return nil end
    local gc = nil
    for gd, ge in ipairs(getgc(true)) do
        if type(ge) == "table" and rawget(ge, "player") == h and rawget(ge, "radius") ~= nil and type(ge.setActive) == "function" then
            gc = ge
        end
    end
    fm = gc
    return gc
end

local function gf(gg)
    local gh = h.Character
    local gi = (h:GetAttribute("KenUnlocked") == true) or (gh and e:HasTag(gh, "Ken"))
    if not gh or not gi then
        if gg then m("Observation (Ken)", "Not learned yet (KenUnlocked=false, requires Lv.300+ and $750,000)", 3.5, "K") end
        return false
    end
    local gj = h:FindFirstChild("InstinctDodges")
    if not gh:FindFirstChild("KenDisabled") and not gh:FindFirstChild("InRaid") and (not gj or gj.Value > 0) then
        local gk = fz(gg)
        local gl = (h:GetAttribute("KenActive") == true)
        local gm = (gk and gk.active == true)
        if not gm or not gl then
            local gn = h:FindFirstChild("VisionRadius")
            if gk then
                if gn and tonumber(gn.Value) and (tonumber(gk.radius) or 0) < gn.Value then
                    gk.radius = gn.Value
                end
                if not gk.active then
                    pcall(function() gk:setActive(true) end)
                end
            end
            local go = os.clock()
            if gg or not gl or (go - fl) >= 0.4 then
                fl = go
                local gp = k:FindFirstChild("CommE")
                if gp then pcall(function() gp:FireServer("Ken", true) end) end
            end
            if gg then m("Observation (Ken)", "Activated Observation Haki", 2, "K") end
        elseif gg then
            m("Observation (Ken)", "Observation Haki is already active", 2, "K")
        end
    elseif gg then
        m("Observation (Ken)", "Ken paused (No dodges / Disabled / InRaid)", 2.5, "K")
    end
    return true
end

do
    local function gq(gr)
        if not gr then return end
        fm = nil
        table.insert(aj.conns, gr:GetAttributeChangedSignal("BusoVisualActive"):Connect(function()
            if not aj.alive or not ak() then return end
            if gr:GetAttribute("BusoVisualActive") ~= true then
                task.defer(function() ft(false) end)
            end
        end))
        table.insert(aj.conns, gr.ChildRemoved:Connect(function(gs)
            if not aj.alive then return end
            if al() and (gs.Name == "KenDisabled" or gs.Name == "InRaid") then
                task.defer(function() gf(false) end)
            elseif ak() and gs.Name:find("_BusoLayer", 1, true) then
                task.defer(function() ft(false) end)
            end
        end))
        if ak() then
            task.defer(function() ft(false) end)
        end
        if al() then
            task.spawn(function()
                for gt = 1, 10 do
                    task.wait(0.25)
                    if not aj.alive or not al() or h.Character ~= gr then break end
                    gf(false)
                    local gu = fz(false)
                    if gu and gu.active and h:GetAttribute("KenActive") == true then break end
                end
            end)
        end
    end
    gq(h.Character)
    table.insert(aj.conns, h.CharacterAdded:Connect(gq))
    table.insert(aj.conns, h:GetAttributeChangedSignal("KenActive"):Connect(function()
        if not aj.alive or not al() then return end
        if h:GetAttribute("KenActive") ~= true then
            task.defer(function() gf(false) end)
        end
    end))
    local gv = h:FindFirstChild("InstinctDodges")
    if gv and gv:IsA("ValueBase") then
        table.insert(aj.conns, gv.Changed:Connect(function(gw)
            if aj.alive and al() and tonumber(gw) and gw > 0 then
                task.defer(function() gf(false) end)
            end
        end))
    end
end

do
    local gx = os.clock()
    local gz = 0
    local ha = 0
    local hb = 1
    local hc = false
    local hd = nil
    local he = 0
    local hf = 0
    local hg = nil
    local hh = 0

    local hi = 7.5
    local hj = 1000
    local hk = 1000
    local hl = 1800
    local hm = 150
    local hn = 30
    local ho = 0.75
    local hp = 0

    local function hq(hr, hs, ht, hu)
        local hv = os.clock()
        local hw = math.clamp(hv - gx, 0.001, 0.05)
        gx = hv
        local hx = hr.Position
        local hy = hs - hx
        local hz = hy.Magnitude
        if hz > hl then
            local ia = hs + Vector3.new(0, 4, 0)
            hr.CFrame = (hu and (hu - ia).Magnitude > 0.2) and CFrame.lookAt(ia, hu) or CFrame.new(ia)
            hr.AssemblyLinearVelocity = Vector3.zero
            hr.AssemblyAngularVelocity = Vector3.zero
            return false
        end
        local ib = (hz > 500) and math.min(ht, hk) or ht
        local ic = ib * hw
        local id = (hz <= ic) and hs or (hx + hy.Unit * ic)
        if hu and (hu - id).Magnitude > 0.2 then
            hr.CFrame = CFrame.lookAt(id, hu)
        else
            hr.CFrame = CFrame.new(id)
        end
        hr.AssemblyLinearVelocity = Vector3.zero
        hr.AssemblyAngularVelocity = Vector3.zero
        return hz <= math.max(ic, 3.5)
    end

    local function ie(ig, ih, ii, ij)
        local ik = os.clock()
        if (ih - ig.Position).Magnitude > hm and (ik - hp) >= ho then
            hp = ik
            local il = ih + Vector3.new(0, hn, 0)
            local im = (ij and (ij - il).Magnitude > 0.2) and CFrame.lookAt(il, ij) or CFrame.new(il)
            local io = ig.Parent
            if io and io:IsA("Model") then
                io:PivotTo(im)
            else
                ig.CFrame = im
            end
            ig.AssemblyLinearVelocity = Vector3.zero
            ig.AssemblyAngularVelocity = Vector3.zero
            gx = os.clock()
            return false
        end
        return hq(ig, ih, ii, ij)
    end

    local ip = 0.165
    local iq = 15
    local ir = (debug and debug.getupvalue) or getupvalue
    local is = (debug and debug.setupvalue) or setupvalue
    local it = (debug and debug.getinfo) or getinfo
    local iu = 0
    local iv, iw = nil, nil
    local ix = 0
    local iy = nil
    pcall(function()
        local iz = c:FindFirstChild("DialogueController")
        if iz then
            local ja = require(iz)
            if type(ja) == "table" then iy = ja end
        end
    end)

    local function jb(jc)
        local jd, je = jc:FindFirstChild("Stun"), jc:FindFirstChild("DisableMovement")
        if not (jd and jd:IsA("NumberValue") and je and je:IsA("NumberValue")) then return false end
        return jd.Value >= 1 or je.Value >= 1
    end

    local function jf(jg)
        return jg:GetAttribute("HoldingSkill") == true or jg:GetAttribute("UsingSkill") == true
            or jg:GetAttribute("SkillBusy") == true or h:GetAttribute("GlobalSkillBusy") == true
            or (iy ~= nil and iy.Active == true)
    end

    local function jh(ji)
        if type(ji) ~= "function" or not it then return false end
        local jj, jk = pcall(it, ji)
        return jj and type(jk) == "table" and jk.nups == iq
    end

    local function jl(jm)
        local jn = {}
        local function jo(jp)
            if type(jp) == "table" then
                for jq, jr in ipairs(jp) do jn[#jn + 1] = jr end
            end
        end
        if filtergc then
            local js, jt = pcall(filtergc, "function", { Name = "attackMelee", Script = jm })
            if js then jo(jt) end
            if #jn == 0 then
                js, jt = pcall(filtergc, "function", { Name = "attackMelee" })
                if js then jo(jt) end
            end
        end
        if #jn == 0 and getsenv then
            local ju, jv = pcall(getsenv, jm)
            if ju and type(jv) == "table" and type(jv.attackMelee) == "function" then jn[1] = jv.attackMelee end
        end
        for jw, jx in ipairs(jn) do
            if jh(jx) then return jx end
        end
        return nil
    end

    local function jy()
        local jz, ka = c:FindFirstChild("Controllers"), c:FindFirstChild("Modules")
        local kb = jz and jz:FindFirstChild("CombatController")
        local kc = ka and ka:FindFirstChild("CombatUtil")
        assert(kb and kc, "CombatController / CombatUtil module not found")
        local kd, ke = require(kb), require(kc)
        assert(type(kd) == "table" and type(kd.Attack) == "function", "controller.Attack missing")
        assert(type(ke) == "table" and type(ke.GetWeaponName) == "function" and type(ke.GetWeaponData) == "function", "CombatUtil API missing")

        local kf = { controller = kd, lockCleared = false }
        function kf.weaponType(kg)
            local kh, ki = pcall(function() return ke:GetWeaponData(ke:GetWeaponName(kg)) end)
            if kh and type(ki) == "table" then return ki.WeaponType end
            return nil
        end
        local kj = jl(kb)
        if kj and ir and is then
            kf.lockCleared = true
            function kf.clearLock()
                for kk = 1, iq do
                    local kl, km = pcall(ir, kj, kk)
                    if kl and km == true then pcall(is, kj, kk, false) end
                end
            end
        end
        return kf
    end

    local function kn()
        if iv == nil then
            local ko, kp = pcall(jy)
            if ko and kp then
                iv = kp
            else
                iv, iw = false, tostring(kp)
                warn("[AutoFarm] M1 controller (CombatController) unavailable: " .. iw)
            end
        end
        return iv or nil
    end

    weaponTypeResolver = function(tool)
        local combatInfo = kn()
        if combatInfo then
            return combatInfo.weaponType(tool)
        end
        return nil
    end

    local function kq(kr, ks)
        local kt, ku = pcall(kr.controller.Attack, kr.controller, ks)
        if kr.clearLock then kr.clearLock() end
        if kt then
            ix = 0
            return true
        end
        ix = ix + 1
        if ix >= 8 then
            iv, iw = false, tostring(ku)
            warn("[AutoFarm] M1 controller disabled, Attack() keeps erroring: " .. iw)
        end
        return false
    end

    local function kv(kw)
        local kx = os.clock()
        local ky = dx(kw)
        if not ky or ky.Parent ~= kw then
            aj.attackMode = "-"
            return false
        end

        local kz = string.lower(ky.Name)
        local la = (kz == "combat") or (ky:FindFirstChild("CombatClient") ~= nil)
        local lb = ky:FindFirstChild("RemoteEvent")
        local lc = ky:FindFirstChild("Remote")
        local ld = (la and lc and lc:IsA("RemoteEvent")) and true or false
        local le = (not la) and lb and lb:IsA("RemoteEvent")
            and (ky:FindFirstChild("BlackLegClient") ~= nil or lc ~= nil
                or kz:find("black leg", 1, true) or kz:find("electric", 1, true)
                or kz:find("water kung", 1, true) or kz:find("sharkman", 1, true))
        local lf = (not la) and (not le) and lc and lc:IsA("RemoteEvent")
            and ((q and q[ky.Name] ~= nil) or ky:FindFirstChild("M1") ~= nil
                or kz:find("blade", 1, true) or kz:find("saber", 1, true)
                or kz:find("katana", 1, true) or kz:find("cutlass", 1, true)
                or kz:find("sword", 1, true) or kz:find("bisento", 1, true)
                or kz:find("pole", 1, true) or kz:find("trident", 1, true)
                or kz:find("saw", 1, true) or kz:find("jitte", 1, true)
                or kz:find("pipe", 1, true) or kz:find("warden", 1, true)
                or kz:find("cane", 1, true) or kz:find("mace", 1, true)
                or kz:find("shisui", 1, true) or kz:find("yoru", 1, true))

        -- CombatController.Attack is the game's primary attack path for tools
        -- that expose LocalEquippedWeaponPointer. It is not a skill activation.
        local lg = nil
        if ky:FindFirstChild("LocalEquippedWeaponPointer") then
            local lh = kn()
            if lh then
                local li = normalizeWeaponCategory(lh.weaponType(ky))
                if li == l.weaponStyle then lg = lh end
            end
        end

        -- All weapon categories share the same basic-attack cooldown and gates.
        aj.attackMode = "M1"
        if kx < iu then return false end

        local lj = kw:FindFirstChildOfClass("Humanoid")
        if (lj and lj.Sit) or jb(kw) or jf(ky) then return false end

        if kx - iu > ip then
            iu = kx + ip
        else
            iu = iu + ip
        end

        -- Prefer the game's CombatController basic-attack API whenever the
        -- equipped tool exposes its controller pointer. Some fighting styles
        -- (including Electric) also contain RemoteEvents, but those remotes
        -- are not necessarily the M1 endpoint; sending a guessed payload there
        -- can silently do nothing. The controller path keeps this strictly M1.
        if lg then
            return kq(lg, ky)
        elseif ld then
            -- Fallback for the default Combat tool / CombatClient.
            local lk = 5
            local ll = ((hb - 1) % lk) + 1
            local ok = pcall(function() lc:FireServer(ll) end)
            if ok then hb = (ll % lk) + 1 end
            return ok
        elseif le then
            -- Fighting styles such as Electric use the explicit M1 remote.
            local ok = pcall(function() lb:FireServer("M1", hb) end)
            if ok then hb = (hb % 3) + 1 end
            return ok
        elseif lf then
            -- Sword remote combo: primary attacks only; no skill keys/actions.
            local lm = ((hb - 1) % 4) + 1
            local ok = pcall(function() lc:FireServer(lm) end)
            if ok then hb = (lm % 4) + 1 end
            return ok
        end

        -- Do not fall back to Tool:Activate(), which may trigger a fruit/tool ability.
        aj.attackMode = "-"
        return false
    end

    local function lw(lx, ly)
        local lz = workspace:FindFirstChild("Enemies")
        if not lz then return ly end
        local ma = ly
        local mb = 1
        local mc = os.clock()
        for md, me in ipairs(lz:GetChildren()) do
            if me:IsA("Model") and am(me.Name) == lx and not (aj.badMobs[me] and aj.badMobs[me] > mc) then
                local mf = me:FindFirstChildOfClass("Humanoid")
                local mg = me:FindFirstChild("HumanoidRootPart")
                if mf and mf.Health > 0 and mg then
                    local mh = (mg.Position - ly).Magnitude
                    if mh > 0.2 and mh <= 9.0 then
                        ma = ma + mg.Position
                        mb = mb + 1
                    end
                end
            end
        end
        return (mb > 1) and (ma / mb) or ly
    end

    local function clearTarget()
        aj.target = nil
        aj.targetHp = nil
        aj.targetDist = nil
    end

    -- Selects the highest-level boss that is both eligible (player level)
    -- and currently alive in workspace.Enemies. The Beta cap is level 750.
    local function findSpawnedBoss(playerLevel)
        local enemies = workspace:FindFirstChild("Enemies")
        if not enemies then return nil, nil end

        local maxLevel = math.min(math.floor(tonumber(playerLevel) or 1), 750)
        local character = h.Character
        local root = character and character:FindFirstChild("HumanoidRootPart")
        local origin = root and root.Position or Vector3.zero

        for _, record in ipairs(bossPriority) do
            local entry = record.entry
            if entry.req <= maxLevel then
                local bestModel, bestDistance = nil, math.huge
                for _, model in ipairs(enemies:GetChildren()) do
                    if model:IsA("Model") and am(model.Name) == entry.mob then
                        local humanoid = model:FindFirstChildOfClass("Humanoid")
                        local modelRoot = model:FindFirstChild("HumanoidRootPart")
                        if humanoid and humanoid.Health > 0
                            and humanoid:GetState() ~= Enum.HumanoidStateType.Dead
                            and modelRoot and modelRoot.Position.Y > -500 then
                            local distance = (modelRoot.Position - origin).Magnitude
                            if distance < bestDistance then
                                bestDistance = distance
                                bestModel = model
                            end
                        end
                    end
                end
                if bestModel then
                    return entry, bestModel
                end
            end
        end

        return nil, nil
    end

    table.insert(aj.conns, b.Heartbeat:Connect(function()
        if not aj.alive then return end
        local mi = os.clock()
        local mj = h.Character
        local mk = mj and mj:FindFirstChild("HumanoidRootPart")
        local ml = mj and mj:FindFirstChildOfClass("Humanoid")

        if not (mj and mk and ml and ml.Health > 0) then
            dq(mj, false)
            hg = nil
            hd = nil
            clearTarget()
            aj.statusText = l.autoFarmLevel and "Waiting for character" or "OFF"
            return
        end

        if not (l.autoFarmLevel or l.autoBoss) then
            hg = nil
            hd = nil
            if next(aj.savedCol) ~= nil then
                dq(mj, false)
            end
            gx = os.clock()
            clearTarget()
            aj.statusText = "OFF (Lv." .. tostring(aj.level) .. ")"
            return
        end

        clearTarget()

        do
            local mm = nil
            local mn = nil
            local mo = "Farming "

            if not mm and l.autoFarmLevel then
                if l.autoFarmLevel and aj.level >= 700 and ay() ~= "Dressrosa"
                    and not (l.autoBoss and findSpawnedBoss(aj.level)) then
                    local mp = k:FindFirstChild("CommF__2")
                    if mp then
                        if (mi - aj.lastDressQuery) >= 1.5 and not aj.dressActionBusy then
                            aj.lastDressQuery = mi
                            aj.dressActionBusy = true
                            task.spawn(function()
                                local mq, mr = pcall(function() return mp:InvokeServer("DressrosaQuestProgress") end)
                                if mq and type(mr) == "table" then aj.dressProg = mr end
                                local ms, mt = pcall(function() return mp:InvokeServer("DressrosaQuestProgress", "Dressrosa") end)
                                if ms then aj.dressUnlocked = mt end
                                aj.dressActionBusy = false
                            end)
                        end

                        if aj.dressUnlocked == 0 then
                            aj.statusText = "Second Sea: Teleporting..."
                            if not aj.dressActionBusy and (mi - aj.lastDressAct) >= 5.0 then
                                aj.lastDressAct = mi
                                aj.dressActionBusy = true
                                m("Second Sea unlocked", "Teleporting to Dressrosa...", 3, "2")
                                task.spawn(function()
                                    pcall(function() mp:InvokeServer("TravelDressrosa") end)
                                    aj.dressActionBusy = false
                                end)
                            end
                            return
                        elseif type(aj.dressProg) == "table" then
                            local mu = aj.dressProg
                            if not mu.TalkedDetective then
                                aj.statusText = "Second Sea: Talking Detective..."
                                if not aj.dressActionBusy and (mi - aj.lastDressAct) >= 2.0 then
                                    aj.lastDressAct = mi
                                    aj.dressActionBusy = true
                                    task.spawn(function()
                                        pcall(function() mp:InvokeServer("DressrosaQuest", "Detective") end)
                                        local mv, mw = pcall(function() return mp:InvokeServer("DressrosaQuestProgress") end)
                                        if mv and type(mw) == "table" then aj.dressProg = mw end
                                        local mx, my = pcall(function() return mp:InvokeServer("DressrosaQuestProgress", "Dressrosa") end)
                                        if mx then aj.dressUnlocked = my end
                                        aj.dressActionBusy = false
                                    end)
                                end
                                return
                            elseif not mu.UsedKey then
                                aj.statusText = "Second Sea: Unlocking Ice Door..."
                                local mz = workspace:FindFirstChild("Map") and workspace.Map:FindFirstChild("Ice")
                                local na = mz and mz:FindFirstChild("Door")
                                local nb = h:FindFirstChild("Backpack")
                                local nc = mj:FindFirstChild("Key") or (nb and nb:FindFirstChild("Key"))
                                if nc and nc.Parent ~= mj and ml then
                                    pcall(function() ml:EquipTool(nc) end)
                                end
                                local nd = (na and na:IsA("BasePart") and (na.Position + Vector3.new(0, 0, -4))) or Vector3.new(1344.5, 42.3, -1332.0)
                                dq(mj, true)
                                if (nd - mk.Position).Magnitude > 8 then
                                    hq(mk, nd, hj, na and na:IsA("BasePart") and na.Position or nd)
                                else
                                    mk.CFrame = CFrame.new(nd)
                                    mk.AssemblyLinearVelocity = Vector3.zero
                                    mk.AssemblyAngularVelocity = Vector3.zero
                                    if na and nc and nc:FindFirstChild("Handle") and firetouchinterest then
                                        pcall(firetouchinterest, nc.Handle, na, 0)
                                        pcall(firetouchinterest, nc.Handle, na, 1)
                                    end
                                    if not aj.dressActionBusy and (mi - aj.lastDressAct) >= 1.5 then
                                        aj.lastDressAct = mi
                                        aj.dressActionBusy = true
                                        task.spawn(function()
                                            pcall(function() mp:InvokeServer("DressrosaQuestProgress", "UseKey") end)
                                            local ne, nf = pcall(function() return mp:InvokeServer("DressrosaQuestProgress") end)
                                            if ne and type(nf) == "table" then aj.dressProg = nf end
                                            aj.dressActionBusy = false
                                        end)
                                    end
                                end
                                return
                            elseif not mu.KilledIceBoss then
                                local ng = cz("Ice Admiral")
                                if ng then
                                    local nh = workspace:FindFirstChild("Map") and workspace.Map:FindFirstChild("Ice")
                                    local ni = nh and nh:FindFirstChild("Door")
                                    if ni and ni:IsA("BasePart") then
                                        ni.CanCollide = false
                                        ni.Transparency = 1
                                    end
                                    mm = "Ice Admiral"
                                    mn = cl("Ice Admiral") or Vector3.new(1266.1, 26.8, -1399.6)
                                    mo = "Second Sea: "
                                else
                                    mo = "Wait Ice Admiral | "
                                end
                            else
                                aj.statusText = "Second Sea: Completing Quest..."
                                if not aj.dressActionBusy and (mi - aj.lastDressAct) >= 2.0 then
                                    aj.lastDressAct = mi
                                    aj.dressActionBusy = true
                                    task.spawn(function()
                                        pcall(function() mp:InvokeServer("DressrosaQuest", "Detective") end)
                                        local nj, nk = pcall(function() return mp:InvokeServer("DressrosaQuestProgress") end)
                                        if nj and type(nk) == "table" then aj.dressProg = nk end
                                        local nl, nm = pcall(function() return mp:InvokeServer("DressrosaQuestProgress", "Dressrosa") end)
                                        if nl then
                                            aj.dressUnlocked = nm
                                            if nm == 0 then aj.lastDressAct = 0 end
                                        end
                                        aj.dressActionBusy = false
                                    end)
                                end
                                return
                            end
                        else
                            aj.statusText = "Second Sea: Checking progress..."
                            return
                        end
                    end
                end

                if not mm then
                    local nn, no = bu()
                    if hc and not nn then
                        gz = 0
                        if not aj.questSyncPending then
                            aj.questSyncPending = true
                            task.spawn(function()
                                pcall(ap, true)
                                aj.questSyncPending = false
                            end)
                        end
                    end
                    hc = (nn == true)

                    local bossEntry, bossModel
                    if l.autoBoss then
                        local np = h:FindFirstChild("Level") or (h:FindFirstChild("Data") and h.Data:FindFirstChild("Level"))
                        if np and np:IsA("ValueBase") and tonumber(np.Value) then
                            aj.level = tonumber(np.Value)
                        end
                        bossEntry, bossModel = findSpawnedBoss(aj.level)
                    end

                    local activeBossQuest = bossEntry and nn and no == bossEntry.mob
                    if bossEntry and ((not nn) or activeBossQuest) then
                        if bossEntry.table and not activeBossQuest then
                            local bossQuestKey = bossEntry.table .. "_" .. tostring(bossEntry.num)
                            local retryAt = aj.badQuests[bossQuestKey] or 0
                            if retryAt <= mi and not aj.questBusy and (mi - gz) >= 0.15 then
                                gz = mi
                                aj.questBusy = true
                                local bossQuest = bossEntry
                                task.spawn(function()
                                    local accepted = cg(bossQuest)
                                    if not accepted and not bu() then
                                        aj.badQuests[bossQuestKey] = os.clock() + 5
                                    end
                                    aj.questBusy = false
                                end)
                            end
                            aj.statusText = "Auto Boss: accepting " .. bossEntry.mob .. " quest"
                            return
                        else
                            mm = bossEntry.mob
                            mn = cl(bossEntry.mob)
                            mo = "Auto Boss: "
                        end
                    elseif nn and no then
                        -- Finish the mission already in progress before switching
                        -- to a newly spawned Auto Boss target.
                        mm = no
                        mn = cl(no)
                    elseif nn then
                        aj.statusText = "Auto Boss: waiting for current quest"
                        return
                    elseif l.autoFarmLevel then
                        local np = h:FindFirstChild("Level") or (h:FindFirstChild("Data") and h.Data:FindFirstChild("Level"))
                        if np and np:IsA("ValueBase") and tonumber(np.Value) then
                            aj.level = tonumber(np.Value)
                        end
                        local nq = bl(aj.level)
                        local nr, ns = ex(aj.level, nq.island)
                        local nt = (nr and ns) and nr or nq
                        mm = nt.mob
                        mn = cl(nt.mob)
                        if nr and ns then mo = "Boss Quest: " end
                        if l.autoQuest and not aj.questBusy and (mi - gz) >= 0.15 then
                            gz = mi
                            aj.questBusy = true
                            local nu = nt
                            task.spawn(function()
                                local nv = cg(nu)
                                if l.autoQuest and not nv and not bu() then
                                    pcall(ap, true)
                                    local nw = bl(aj.level)
                                    local nx, ny = ex(aj.level, nw.island)
                                    local nz = (nx and ny) and nx or nw
                                    nv = cg(nz)
                                    if not nv and not bu() then
                                        aj.badQuests[nz.table .. "_" .. tostring(nz.num)] = os.clock() + 25
                                    end
                                end
                                aj.questBusy = false
                            end)
                        end
                    end
                end
            end

            if mm then
                local oa, ob = cz(mm)
                if oa then
                    hg = nil
                    local oc = oa:FindFirstChild("HumanoidRootPart")
                    local od = oa:FindFirstChildOfClass("Humanoid")
                    if oc and od then
                        aj.target = mm
                        aj.targetHp = (od.MaxHealth > 0) and math.clamp(od.Health / od.MaxHealth, 0, 1) or 0
                        aj.targetDist = (oc.Position - mk.Position).Magnitude
                        local oe = (oa:GetAttribute("IsBoss") == true) or (ag[mm] ~= nil)
                        local of = lw(mm, oc.Position)
                        local og = mj:FindFirstChild("Stun")
                        local oh = og and og:IsA("NumberValue") and og.Value >= 1
                        local oi = (l.weaponStyle == "Gun" or l.weaponStyle == "Blox Fruit")
                        local oj = oi and (oe and 10.5 or 9.5) or (oe and 7.0 or hi)
                        local ok = oh and 22.0 or oj
                        local ol = (oe and oi and not oh) and Vector3.new(math.cos(mi * 4.5) * 2.5, ok, math.sin(mi * 4.5) * 2.5) or Vector3.new(0, ok, 0)
                        local om = of + ol
                        local on = (om - mk.Position).Magnitude
                        dq(mj, true)
                        if on <= 16.0 then
                            mk.CFrame = ((of - om).Magnitude > 0.05) and CFrame.lookAt(om, of) or CFrame.new(om)
                            mk.AssemblyLinearVelocity = Vector3.zero
                            mk.AssemblyAngularVelocity = Vector3.zero
                            local oo = oa:FindFirstChild("Logia")
                            local op = l.autoBuso or (oo and oo:IsA("NumberValue") and oo.Value >= 1)
                            if op and not fo(mj) and (mi - ha) >= 0.28 then
                                ha = mi
                                ft(false)
                            end
                            if not oh then
                                kv(mj)
                            end

                            local oq = oe and 6.0 or 1.60
                            if hd ~= oa then
                                hd = oa
                                he = od.Health
                                hf = mi
                            elseif od.Health < he then
                                he = od.Health
                                hf = mi
                            elseif (mi - hf) >= oq then
                                aj.badMobs[oa] = mi + 10
                                hd = nil
                            end
                        else
                            hd = nil
                            ie(mk, om, hj, of)
                        end
                        aj.statusText = string.format("%s%s (%.0f) [%s]", mo, mm, ob or 0, aj.attackMode)
                        return
                    end
                elseif mn then
                    hd = nil
                    dq(mj, true)
                    local ot = mn + Vector3.new(0, 18, 0)
                    if (ot - mk.Position).Magnitude <= 4 then
                        mk.CFrame = CFrame.new(ot)
                        mk.AssemblyLinearVelocity = Vector3.zero
                        mk.AssemblyAngularVelocity = Vector3.zero
                        if l.autoFarmLevel then
                            if hg ~= mm then
                                hg = mm
                                hh = mi
                            elseif (mi - hh) >= 12.0 then
                                local ou = bl(aj.level)
                                if ou and ou.mob == mm then
                                    aj.badQuests[ou.table .. "_" .. tostring(ou.num)] = mi + 25
                                end
                                hg = nil
                            end
                        end
                    else
                        hg = nil
                        ie(mk, ot, hj, mn)
                    end
                    aj.target = mm
                    aj.statusText = "Waiting spawn: " .. mm
                    return
                end
            end
        end

        hg = nil
        hd = nil
        if next(aj.savedCol) ~= nil then
            dq(mj, false)
        end
        gx = os.clock()
        aj.statusText = "Idle (Lv." .. tostring(aj.level) .. ")"
    end))
end

task.spawn(function()
    local ov = 0
    local ow = 0
    while aj.alive do
        pcall(ap, false)
        local ox = os.clock()

        if ak() and (ox - ov) >= 0.35 then
            ov = ox
            pcall(ft, false)
        end

        if al() and (ox - ow) >= 0.50 then
            ow = ox
            pcall(gf, false)
        end

        task.wait(0.45)
    end
end)

-- Auto Chest: touches every spawned chest part without moving the character.
local chestTouchTimes = setmetatable({}, { __mode = "k" })
local function getChestTouchRoot()
    local character = h.Character
    if not character then return nil end
    return character:FindFirstChild("HumanoidRootPart") or character:FindFirstChildWhichIsA("BasePart")
end

task.spawn(function()
    while aj.alive do
        if l.autoChest then
            local chestFolder = workspace:FindFirstChild("Chests")
            local touchRoot = getChestTouchRoot()
            if chestFolder and touchRoot and type(firetouchinterest) == "function" then
                for _, chestPart in ipairs(chestFolder:GetDescendants()) do
                    if not aj.alive or not l.autoChest then break end
                    if chestPart:IsA("BasePart") then
                        local now = os.clock()
                        local previous = chestTouchTimes[chestPart]
                        if not previous or (now - previous) >= 0.1 then
                            chestTouchTimes[chestPart] = now
                            pcall(firetouchinterest, touchRoot, chestPart, 0)
                            pcall(firetouchinterest, touchRoot, chestPart, 1)
                        end
                    end
                end
            end
        end
        task.wait(0.1)
    end
end)

table.insert(aj.conns, h.Idled:Connect(function()
    if not aj.alive or not l.antiAfk then return end
    pcall(function()
        f:CaptureController()
        f:ClickButton2(Vector2.new())
    end)
end))

local oy = Instance.new("ScreenGui")
oy.Name = "_AL_Hud"
oy.ResetOnSpawn = false
oy.IgnoreGuiInset = true
oy.DisplayOrder = 50
pcall(function() if syn and syn.protect_gui then syn.protect_gui(oy) end end)
oy.Parent = i

local function buildHud()
    local TweenService = game:GetService("TweenService")

    local WHITE = Color3.fromRGB(255, 255, 255)
    local BLACK = Color3.fromRGB(0, 0, 0)
    local PANEL = Color3.fromRGB(22, 22, 22)
    local TRACK = Color3.fromRGB(34, 34, 34)
    local LINE = Color3.fromRGB(58, 58, 58)
    local MUTED = Color3.fromRGB(128, 128, 128)
    local SOFT = Color3.fromRGB(170, 170, 170)
    local SILVER = Color3.fromRGB(226, 226, 226)
    local FONT_BOLD = Enum.Font.GothamBold
    local FONT_BLACK = Enum.Font.GothamBlack
    local FONT_MEDIUM = Enum.Font.GothamMedium
    local FONT_REGULAR = Enum.Font.Gotham
    local FONT_MONO = Enum.Font.RobotoMono
    local CENTER = Enum.TextXAlignment.Center
    local RIGHT = Enum.TextXAlignment.Right
    local DOT = " \u{00B7} "
    local ARROW = " \u{2192} "

    local SCALE = (d.TouchEnabled and not d.KeyboardEnabled) and 0.56 or 0.78
    local ui = {}
    local chromeGradients = {}

    local function round(obj, radius)
        local corner = Instance.new("UICorner")
        corner.CornerRadius = (radius == "full") and UDim.new(0.5, 0) or UDim.new(0, radius)
        corner.Parent = obj
        return corner
    end

    local function outline(obj, color, thickness, transparency)
        local line = Instance.new("UIStroke")
        line.Color = color
        line.Thickness = thickness
        line.Transparency = transparency or 0
        line.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        line.Parent = obj
        return line
    end

    local function box(parent, x, y, w, h, color, radius)
        local obj = Instance.new("Frame")
        obj.BorderSizePixel = 0
        obj.Position = UDim2.fromOffset(x, y)
        obj.Size = UDim2.fromOffset(w, h)
        obj.BackgroundColor3 = color
        if radius then round(obj, radius) end
        obj.Parent = parent
        return obj
    end

    local function makeText(parent, str, x, y, w, h, size, color, font, align)
        local obj = Instance.new("TextLabel")
        obj.BackgroundTransparency = 1
        obj.BorderSizePixel = 0
        obj.Position = UDim2.fromOffset(x, y)
        obj.Size = UDim2.fromOffset(w, h)
        obj.Font = font or FONT_BOLD
        obj.TextSize = size
        obj.TextColor3 = color or WHITE
        obj.TextXAlignment = align or Enum.TextXAlignment.Left
        obj.TextYAlignment = Enum.TextYAlignment.Center
        obj.TextTruncate = Enum.TextTruncate.AtEnd
        obj.Text = str
        obj.Parent = parent
        return obj
    end

    local function autoText(parent, str, h, size, color, font)
        local obj = Instance.new("TextLabel")
        obj.BackgroundTransparency = 1
        obj.BorderSizePixel = 0
        obj.Size = UDim2.fromOffset(0, h)
        obj.AutomaticSize = Enum.AutomaticSize.X
        obj.Font = font or FONT_BOLD
        obj.TextSize = size
        obj.TextColor3 = color or WHITE
        obj.Text = str
        obj.Parent = parent
        return obj
    end

    local function makeRow(parent, spacing)
        local holder = Instance.new("Frame")
        holder.BackgroundTransparency = 1
        holder.BorderSizePixel = 0
        holder.AutomaticSize = Enum.AutomaticSize.XY
        holder.Size = UDim2.fromOffset(0, 0)
        local list = Instance.new("UIListLayout")
        list.FillDirection = Enum.FillDirection.Horizontal
        list.Padding = UDim.new(0, spacing)
        list.SortOrder = Enum.SortOrder.LayoutOrder
        list.VerticalAlignment = Enum.VerticalAlignment.Center
        list.Parent = holder
        holder.Parent = parent
        return holder
    end

    local function pad(obj, left, right)
        local padding = Instance.new("UIPadding")
        padding.PaddingLeft = UDim.new(0, left)
        padding.PaddingRight = UDim.new(0, right)
        padding.Parent = obj
        return padding
    end

    local function tracked(parent, str, h, size, color, font, spacing)
        local holder = makeRow(parent, spacing)
        for idx = 1, #str do
            local part = autoText(nil, string.sub(str, idx, idx), h, size, color, font)
            part.LayoutOrder = idx
            part.Parent = holder
        end
        return holder
    end

    local function chrome(obj, thickness)
        local line = outline(obj, WHITE, thickness)
        local grad = Instance.new("UIGradient")
        grad.Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0, Color3.fromRGB(64, 64, 64)),
            ColorSequenceKeypoint.new(0.22, Color3.fromRGB(246, 246, 246)),
            ColorSequenceKeypoint.new(0.5, Color3.fromRGB(70, 70, 70)),
            ColorSequenceKeypoint.new(0.78, Color3.fromRGB(236, 236, 236)),
            ColorSequenceKeypoint.new(1, Color3.fromRGB(64, 64, 64)),
        })
        grad.Parent = line
        chromeGradients[#chromeGradients + 1] = grad
        return line
    end

    local function powerIcon(parent, size, thickness)
        local holder = Instance.new("Frame")
        holder.BackgroundTransparency = 1
        holder.BorderSizePixel = 0
        holder.AnchorPoint = Vector2.new(0.5, 0.5)
        holder.Position = UDim2.fromScale(0.5, 0.5)
        holder.Size = UDim2.fromOffset(size, size)

        local ringSize = size - thickness * 2
        local ring = Instance.new("Frame")
        ring.BackgroundTransparency = 1
        ring.BorderSizePixel = 0
        ring.AnchorPoint = Vector2.new(0.5, 0.5)
        ring.Position = UDim2.fromScale(0.5, 0.5)
        ring.Size = UDim2.fromOffset(ringSize, ringSize)
        round(ring, "full")
        local ringLine = outline(ring, WHITE, thickness)
        ring.Parent = holder

        local gap = Instance.new("Frame")
        gap.BorderSizePixel = 0
        gap.AnchorPoint = Vector2.new(0.5, 0)
        gap.Position = UDim2.fromScale(0.5, 0)
        gap.Size = UDim2.fromOffset(size * 0.34, size * 0.3)
        gap.Parent = holder

        local stem = Instance.new("Frame")
        stem.BorderSizePixel = 0
        stem.AnchorPoint = Vector2.new(0.5, 0)
        stem.Position = UDim2.new(0.5, 0, 0, -size * 0.04)
        stem.Size = UDim2.fromOffset(thickness, size * 0.5)
        round(stem, "full")
        stem.Parent = holder

        holder.Parent = parent

        local api = { holder = holder }
        function api.set(iconColor, gapColor)
            ringLine.Color = iconColor
            stem.BackgroundColor3 = iconColor
            gap.BackgroundColor3 = gapColor
        end
        api.set(WHITE, BLACK)
        return api
    end

    local ARC_MASK = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0),
        NumberSequenceKeypoint.new(0.499, 0),
        NumberSequenceKeypoint.new(0.501, 1),
        NumberSequenceKeypoint.new(1, 1),
    })

    local function arcRing(parent, x, y, size, thickness, trackColor, arcColor)
        local holder = Instance.new("Frame")
        holder.BackgroundTransparency = 1
        holder.BorderSizePixel = 0
        holder.Position = UDim2.fromOffset(x, y)
        holder.Size = UDim2.fromOffset(size, size)

        local inner = size - thickness * 2
        local track = Instance.new("Frame")
        track.BackgroundTransparency = 1
        track.BorderSizePixel = 0
        track.AnchorPoint = Vector2.new(0.5, 0.5)
        track.Position = UDim2.fromScale(0.5, 0.5)
        track.Size = UDim2.fromOffset(inner, inner)
        round(track, "full")
        outline(track, trackColor, thickness)
        track.Parent = holder

        local function half(clipX, discX)
            local clip = Instance.new("Frame")
            clip.BackgroundTransparency = 1
            clip.BorderSizePixel = 0
            clip.ClipsDescendants = true
            clip.Position = UDim2.fromOffset(clipX, 0)
            clip.Size = UDim2.fromOffset(size / 2, size)
            local disc = Instance.new("Frame")
            disc.BackgroundTransparency = 1
            disc.BorderSizePixel = 0
            disc.AnchorPoint = Vector2.new(0.5, 0.5)
            disc.Position = UDim2.fromOffset(discX, size / 2)
            disc.Size = UDim2.fromOffset(inner, inner)
            round(disc, "full")
            local line = outline(disc, arcColor, thickness)
            local grad = Instance.new("UIGradient")
            grad.Transparency = ARC_MASK
            grad.Parent = line
            disc.Parent = clip
            clip.Parent = holder
            return grad
        end

        local rightGrad = half(size / 2, 0)
        local leftGrad = half(0, size / 2)
        rightGrad.Rotation = 0
        leftGrad.Rotation = 180
        holder.Parent = parent

        local api = { holder = holder }
        function api.set(progress)
            local deg = math.clamp(progress, 0, 1) * 360
            rightGrad.Rotation = math.clamp(deg, 0, 180)
            leftGrad.Rotation = 180 + math.clamp(deg - 180, 0, 180)
        end
        api.set(0)
        return api
    end

    local function makeShell(name, w, h)
        local shell = Instance.new("Frame")
        shell.Name = name
        shell.BackgroundTransparency = 1
        shell.BorderSizePixel = 0
        shell.Size = UDim2.fromOffset(w * SCALE, h * SCALE)
        shell.Parent = oy
        local root = Instance.new("Frame")
        root.Name = "Root"
        root.BackgroundTransparency = 1
        root.BorderSizePixel = 0
        root.Size = UDim2.fromOffset(w, h)
        local scale = Instance.new("UIScale")
        scale.Scale = SCALE
        scale.Parent = root
        root.Parent = shell
        return shell, root
    end

    local function dashedOutline(parent, w, h, color, thickness, dash, gap)
        local radius = h / 2
        local inset = thickness / 2 + 0.5
        local r = radius - inset
        local straight = w - h
        local arc = math.pi * r
        local total = 2 * straight + 2 * arc
        local count = math.floor(total / (dash + gap))
        local spacing = total / count
        for idx = 0, count - 1 do
            local s = idx * spacing + dash / 2
            local px, py, angle
            if s < straight then
                px, py, angle = radius + s, inset, 0
            elseif s < straight + arc then
                local theta = (s - straight) / r - math.pi / 2
                px = (w - radius) + r * math.cos(theta)
                py = radius + r * math.sin(theta)
                angle = math.deg(theta) + 90
            elseif s < 2 * straight + arc then
                local t = s - straight - arc
                px, py, angle = (w - radius) - t, h - inset, 180
            else
                local theta = math.pi / 2 + (s - 2 * straight - arc) / r
                px = radius + r * math.cos(theta)
                py = radius + r * math.sin(theta)
                angle = math.deg(theta) + 90
            end
            local piece = Instance.new("Frame")
            piece.BorderSizePixel = 0
            piece.BackgroundColor3 = color
            piece.AnchorPoint = Vector2.new(0.5, 0.5)
            piece.Position = UDim2.fromOffset(px, py)
            piece.Size = UDim2.fromOffset(dash, thickness)
            piece.Rotation = angle
            round(piece, thickness / 2)
            piece.Parent = parent
        end
    end

    local function questTier(level)
        local curReq, nextReq, nextMob = 0, nil, nil
        for _, entry in ipairs(af) do
            if entry.table and not entry.boss then
                if entry.req <= level and entry.req > curReq then
                    curReq = entry.req
                end
                if entry.req > level and (nextReq == nil or entry.req < nextReq) then
                    nextReq = entry.req
                    nextMob = entry.mob
                end
            end
        end
        return curReq, nextReq, nextMob
    end

    local function islandOf(mob)
        for _, entry in ipairs(af) do
            if entry.mob == mob then return entry.island end
        end
        return nil
    end

    local function seaLabel()
        local world = ay()
        if world == "Main" then return "Sea 1" end
        if world == "Dressrosa" then return "Sea 2" end
        return tostring(world)
    end

    local function formatClock(seconds)
        seconds = math.floor(seconds)
        return string.format("%02d:%02d:%02d", math.floor(seconds / 3600), math.floor(seconds / 60) % 60, seconds % 60)
    end

    local cardShell, cardRoot = makeShell("Card", 448, 560)
    cardShell.Position = UDim2.new(0, 12, 0, 64)
    local card = box(cardRoot, 0, 0, 448, 560, BLACK, 40)
    chrome(card, 2)

    local handle = Instance.new("Frame")
    handle.BackgroundTransparency = 1
    handle.BorderSizePixel = 0
    handle.Size = UDim2.fromOffset(448, 84)
    handle.Parent = card

    local powerBtn = Instance.new("TextButton")
    powerBtn.AutoButtonColor = false
    powerBtn.Text = ""
    powerBtn.BorderSizePixel = 0
    powerBtn.Position = UDim2.fromOffset(22, 22)
    powerBtn.Size = UDim2.fromOffset(52, 52)
    round(powerBtn, "full")
    ui.powerHalo = outline(powerBtn, LINE, 4, 0.4)
    powerBtn.Parent = card
    ui.powerGlyph = powerIcon(powerBtn, 24, 2.5)

    ui.title = makeText(card, "Farming", 86, 28, 196, 24, 18, WHITE, FONT_BOLD)
    ui.subtitle = makeText(card, "Auto Farm Level", 86, 50, 196, 16, 13, SOFT, FONT_REGULAR)

    local timerPill = box(card, 286, 31, 88, 33, PANEL, "full")
    outline(timerPill, LINE, 1)
    ui.timer = makeText(timerPill, "00:00:00", 0, 0, 88, 33, 14, Color3.fromRGB(235, 235, 235), FONT_MONO, CENTER)

    local collapseBtn = Instance.new("TextButton")
    collapseBtn.AutoButtonColor = false
    collapseBtn.Text = ""
    collapseBtn.BorderSizePixel = 0
    collapseBtn.BackgroundColor3 = PANEL
    collapseBtn.Position = UDim2.fromOffset(389, 31)
    collapseBtn.Size = UDim2.fromOffset(33, 33)
    round(collapseBtn, "full")
    outline(collapseBtn, LINE, 1)
    collapseBtn.Parent = card
    box(collapseBtn, 10.5, 15.5, 12, 2, WHITE, 1)

    ui.levelRing = arcRing(card, 22, 90, 134, 10, Color3.fromRGB(32, 32, 32), SILVER)
    local levelTag = tracked(card, "LEVEL", 12, 10, SOFT, FONT_BOLD, 3)
    levelTag.AnchorPoint = Vector2.new(0.5, 0.5)
    levelTag.Position = UDim2.fromOffset(89, 136)
    ui.levelNumber = makeText(card, "1", 22, 148, 134, 36, 32, WHITE, FONT_BLACK, CENTER)

    local targetBadge = Instance.new("Frame")
    targetBadge.BackgroundColor3 = WHITE
    targetBadge.BorderSizePixel = 0
    targetBadge.Position = UDim2.fromOffset(178, 97)
    targetBadge.Size = UDim2.fromOffset(0, 18)
    targetBadge.AutomaticSize = Enum.AutomaticSize.X
    round(targetBadge, "full")
    pad(targetBadge, 9, 9)
    tracked(targetBadge, "TARGET", 18, 10, BLACK, FONT_BLACK, 1.5)
    targetBadge.Parent = card

    ui.targetName = makeText(card, "No target", 178, 124, 244, 30, 24, WHITE, FONT_BOLD)
    ui.targetName.TextScaled = true
    local nameCap = Instance.new("UITextSizeConstraint")
    nameCap.MaxTextSize = 24
    nameCap.MinTextSize = 12
    nameCap.Parent = ui.targetName

    ui.targetInfo = makeText(card, "", 178, 160, 244, 18, 13, MUTED, FONT_REGULAR)

    local hpTrack = box(card, 178, 185, 244, 10, TRACK, "full")
    ui.hpFill = box(hpTrack, 0, 0, 0, 10, WHITE, "full")
    ui.hpFill.Size = UDim2.fromScale(0, 1)
    local hpGrad = Instance.new("UIGradient")
    hpGrad.Color = ColorSequence.new(Color3.fromRGB(110, 110, 110), WHITE)
    hpGrad.Parent = ui.hpFill

    ui.hpText = makeText(card, "HP --", 178, 203, 100, 16, 12, SOFT, FONT_MONO)
    ui.distText = makeText(card, "", 270, 203, 152, 16, 12, SOFT, FONT_MONO, RIGHT)

    local questBar = box(card, 22, 243, 400, 49, WHITE, "full")
    ui.questText = makeText(questBar, "", 18, 0, 280, 49, 14, BLACK, FONT_BOLD)
    local gainPill = Instance.new("Frame")
    gainPill.BackgroundColor3 = BLACK
    gainPill.BorderSizePixel = 0
    gainPill.AnchorPoint = Vector2.new(1, 0.5)
    gainPill.Position = UDim2.new(1, -11, 0.5, 0)
    gainPill.Size = UDim2.fromOffset(0, 27)
    gainPill.AutomaticSize = Enum.AutomaticSize.X
    round(gainPill, "full")
    pad(gainPill, 13, 13)
    ui.gainText = autoText(gainPill, "+0 lv", 27, 13, WHITE, FONT_BOLD)
    gainPill.Parent = questBar

    local function togglePill(x, y, w, h, name, get, set)
        local btn = Instance.new("TextButton")
        btn.AutoButtonColor = false
        btn.Text = ""
        btn.BorderSizePixel = 0
        btn.Position = UDim2.fromOffset(x, y)
        btn.Size = UDim2.fromOffset(w, h)
        round(btn, "full")
        local btnLine = outline(btn, LINE, 1)
        btn.Parent = card

        local group = makeRow(btn, 8)
        group.AnchorPoint = Vector2.new(0.5, 0.5)
        group.Position = UDim2.fromScale(0.5, 0.5)
        local nameLabel = autoText(nil, name, h, 16, BLACK, FONT_BOLD)
        nameLabel.LayoutOrder = 1
        nameLabel.Parent = group

        local badge = Instance.new("Frame")
        badge.BorderSizePixel = 0
        badge.LayoutOrder = 2
        badge.Size = UDim2.fromOffset(0, 19)
        badge.AutomaticSize = Enum.AutomaticSize.X
        round(badge, "full")
        pad(badge, 8, 8)
        local badgeLine = outline(badge, MUTED, 1)
        local badgeText = autoText(badge, "ON", 19, 10, WHITE, FONT_BOLD)
        badge.Parent = group

        local function refreshPill()
            if get() then
                btn.BackgroundColor3 = WHITE
                btn.BackgroundTransparency = 0
                btnLine.Transparency = 1
                nameLabel.TextColor3 = BLACK
                badge.BackgroundColor3 = BLACK
                badge.BackgroundTransparency = 0
                badgeLine.Transparency = 1
                badgeText.TextColor3 = WHITE
                badgeText.Text = "ON"
            else
                btn.BackgroundColor3 = BLACK
                btn.BackgroundTransparency = 1
                btnLine.Transparency = 0
                nameLabel.TextColor3 = MUTED
                badge.BackgroundTransparency = 1
                badgeLine.Transparency = 0
                badgeText.TextColor3 = MUTED
                badgeText.Text = "OFF"
            end
        end

        btn.Activated:Connect(function()
            set(not get())
            refreshPill()
        end)
        refreshPill()
        return refreshPill
    end

    local pillWidth = (400 - 20) / 3
    local refreshBuso = togglePill(22, 310, pillWidth, 48, "Buso",
        function() return l.autoBuso == true end,
        function(value) l.autoBuso = value end)
    local refreshKen = togglePill(22 + pillWidth + 10, 310, pillWidth, 48, "Ken",
        function() return l.autoKen == true end,
        function(value) l.autoKen = value end)
    local refreshAfk = togglePill(22 + (pillWidth + 10) * 2, 310, pillWidth, 48, "Anti-AFK",
        function() return l.antiAfk == true end,
        function(value) l.antiAfk = value end)

    local refreshBoss = togglePill(22, 368, pillWidth, 48, "Auto Boss",
        function() return l.autoBoss == true end,
        function(value) l.autoBoss = value end)
    local refreshChest = togglePill(22 + pillWidth + 10, 368, pillWidth, 48, "Auto Chest",
        function() return l.autoChest == true end,
        function(value) l.autoChest = value end)
    local refreshQuest = togglePill(22 + (pillWidth + 10) * 2, 368, pillWidth, 48, "Auto Quest",
        function() return l.autoQuest == true end,
        function(value) l.autoQuest = value end)

    local weaponBar = box(card, 22, 430, 400, 47, Color3.fromRGB(10, 10, 10), "full")
    outline(weaponBar, LINE, 1)
    local segmentWidth = (400 - 10) / 4
    local weaponPill = box(weaponBar, 5, 5, segmentWidth, 37, WHITE, "full")
    local weaponOptions = {
        { label = "Melee", style = "Melee" },
        { label = "Sword", style = "Sword" },
        { label = "Gun", style = "Gun" },
        { label = "Fruit", style = "Blox Fruit" },
    }
    local weaponButtons = {}

    local function refreshWeapon(animate)
        local selected = 1
        for idx, option in ipairs(weaponOptions) do
            if option.style == l.weaponStyle then selected = idx end
        end
        for idx, button in ipairs(weaponButtons) do
            button.TextColor3 = (idx == selected) and BLACK or MUTED
        end
        local goal = UDim2.fromOffset(5 + (selected - 1) * segmentWidth, 5)
        if animate then
            TweenService:Create(weaponPill, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { Position = goal }):Play()
        else
            weaponPill.Position = goal
        end
    end

    for idx, option in ipairs(weaponOptions) do
        local button = Instance.new("TextButton")
        button.AutoButtonColor = false
        button.BackgroundTransparency = 1
        button.BorderSizePixel = 0
        button.Position = UDim2.fromOffset(5 + (idx - 1) * segmentWidth, 0)
        button.Size = UDim2.fromOffset(segmentWidth, 47)
        button.Font = FONT_BOLD
        button.TextSize = 15
        button.Text = option.label
        button.Parent = weaponBar
        weaponButtons[idx] = button
        button.Activated:Connect(function()
            l.weaponStyle = option.style
            refreshWeapon(true)
        end)
    end
    refreshWeapon(false)

    local footer = makeRow(card, 8)
    footer.AnchorPoint = Vector2.new(0.5, 0.5)
    footer.Position = UDim2.fromOffset(224, 523)
    local footerLabel = autoText(nil, "Quick toggle:", 20, 13, MUTED, FONT_MEDIUM)
    footerLabel.LayoutOrder = 1
    footerLabel.Parent = footer
    local keycap = Instance.new("Frame")
    keycap.BackgroundTransparency = 1
    keycap.BorderSizePixel = 0
    keycap.LayoutOrder = 2
    keycap.Size = UDim2.fromOffset(0, 22)
    keycap.AutomaticSize = Enum.AutomaticSize.X
    round(keycap, 7)
    outline(keycap, LINE, 1)
    pad(keycap, 9, 9)
    autoText(keycap, "RightCtrl", 22, 13, WHITE, FONT_MONO)
    keycap.Parent = footer

    local pillShell, pillRoot = makeShell("Pill", 389, 65)
    pillShell.AnchorPoint = Vector2.new(0.5, 0)
    pillShell.Position = UDim2.new(0.5, 0, 0, 8)
    pillShell.Visible = false

    local pillOn = Instance.new("TextButton")
    pillOn.AutoButtonColor = false
    pillOn.Text = ""
    pillOn.BorderSizePixel = 0
    pillOn.BackgroundColor3 = BLACK
    pillOn.Size = UDim2.fromOffset(389, 65)
    round(pillOn, "full")
    chrome(pillOn, 1.5)
    pillOn.Parent = pillRoot

    ui.miniRing = arcRing(pillOn, 9, 9, 47, 4, Color3.fromRGB(38, 38, 38), SILVER)
    ui.miniLevel = makeText(pillOn, "1", 9, 9, 47, 47, 13, WHITE, FONT_BLACK, CENTER)
    ui.miniName = makeText(pillOn, "No target", 72, 16, 254, 20, 15, WHITE, FONT_BOLD)
    local miniTrack = box(pillOn, 72, 42, 254, 4, TRACK, "full")
    ui.miniFill = box(miniTrack, 0, 0, 0, 4, WHITE, "full")
    ui.miniFill.Size = UDim2.fromScale(0, 1)

    local eqHolder = Instance.new("Frame")
    eqHolder.BackgroundTransparency = 1
    eqHolder.BorderSizePixel = 0
    eqHolder.Position = UDim2.fromOffset(341, 20)
    eqHolder.Size = UDim2.fromOffset(25, 26)
    eqHolder.Parent = pillOn
    local eqBars = {}
    for idx = 1, 4 do
        local bar = box(eqHolder, 0, 0, 4, 10, WHITE, 2)
        bar.AnchorPoint = Vector2.new(0, 1)
        bar.Position = UDim2.fromOffset((idx - 1) * 7, 26)
        eqBars[idx] = bar
    end
    local eqSpeed = { 5.1, 6.7, 4.3, 7.4 }
    local eqPhase = { 0, 1.3, 2.6, 3.9 }

    local pillOff = Instance.new("TextButton")
    pillOff.AutoButtonColor = false
    pillOff.Text = ""
    pillOff.BorderSizePixel = 0
    pillOff.BackgroundColor3 = BLACK
    pillOff.Size = UDim2.fromOffset(389, 65)
    round(pillOff, "full")
    pillOff.Visible = false
    pillOff.Parent = pillRoot
    dashedOutline(pillOff, 389, 65, Color3.fromRGB(96, 96, 96), 1.5, 6, 5)

    local offRing = Instance.new("Frame")
    offRing.BackgroundTransparency = 1
    offRing.BorderSizePixel = 0
    offRing.Position = UDim2.fromOffset(11, 11)
    offRing.Size = UDim2.fromOffset(43, 43)
    round(offRing, "full")
    outline(offRing, Color3.fromRGB(210, 210, 210), 1.5)
    offRing.Parent = pillOff
    local offGlyph = powerIcon(offRing, 18, 2)
    offGlyph.set(WHITE, BLACK)
    makeText(pillOff, "Paused", 72, 14, 200, 20, 15, WHITE, FONT_BOLD)
    makeText(pillOff, "Tap to resume automation", 72, 34, 240, 16, 13, SOFT, FONT_REGULAR)
    ui.offLevel = makeText(pillOff, "Lv.1", 285, 0, 80, 65, 14, SOFT, FONT_BOLD, RIGHT)

    local toastShell, toastRoot = makeShell("Toast", 389, 92)
    toastShell.AnchorPoint = Vector2.new(0.5, 0)
    toastShell.Visible = false
    local toastRest = UDim2.new(0.5, 0, 0, math.floor(8 + 65 * SCALE + 8 + 0.5))
    local toastHidden = UDim2.new(0.5, 0, 0, -math.floor(92 * SCALE + 12))
    toastShell.Position = toastHidden
    local toastCard = box(toastRoot, 0, 0, 389, 92, WHITE, 24)
    local toastTile = box(toastCard, 16, 16, 44, 44, BLACK, 12)
    local toastGlyph = makeText(toastTile, "", 0, 0, 44, 44, 24, WHITE, FONT_BLACK, CENTER)
    toastGlyph.TextScaled = true
    local glyphCap = Instance.new("UITextSizeConstraint")
    glyphCap.MaxTextSize = 24
    glyphCap.MinTextSize = 10
    glyphCap.Parent = toastGlyph
    local toastTitle = makeText(toastCard, "", 74, 14, 299, 22, 16, Color3.fromRGB(10, 10, 10), FONT_BOLD)
    local toastBody = makeText(toastCard, "", 74, 37, 299, 32, 13, Color3.fromRGB(100, 100, 100), FONT_REGULAR)
    toastBody.TextWrapped = true
    toastBody.TextYAlignment = Enum.TextYAlignment.Top
    local toastTrack = box(toastCard, 16, 74, 357, 4, Color3.fromRGB(228, 228, 228), "full")
    local toastFill = box(toastTrack, 0, 0, 357, 4, BLACK, "full")
    toastFill.Size = UDim2.fromScale(1, 1)

    local toastToken = 0
    toastFn = function(title, body, duration, glyph)
        toastToken = toastToken + 1
        local token = toastToken
        duration = tonumber(duration) or 3
        toastTitle.Text = tostring(title)
        toastBody.Text = tostring(body)
        toastGlyph.Text = glyph and tostring(glyph) or string.upper(string.sub(tostring(title), 1, 1))
        toastFill.Size = UDim2.fromScale(1, 1)
        if not toastShell.Visible then
            toastShell.Position = toastHidden
            toastShell.Visible = true
        end
        TweenService:Create(toastShell, TweenInfo.new(0.35, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), { Position = toastRest }):Play()
        TweenService:Create(toastFill, TweenInfo.new(duration, Enum.EasingStyle.Linear), { Size = UDim2.fromScale(0, 1) }):Play()
        task.delay(duration, function()
            if token ~= toastToken or not aj.alive then return end
            local leave = TweenService:Create(toastShell, TweenInfo.new(0.3, Enum.EasingStyle.Quint, Enum.EasingDirection.In), { Position = toastHidden })
            leave:Play()
            leave.Completed:Wait()
            if token == toastToken then
                toastShell.Visible = false
            end
        end)
    end

    local collapsed = false
    local farmSeconds = 0
    local baseLevel = nil
    local startClock = os.clock()
    local fallbackMob = nil
    local fallbackClock = -10
    local hpGoal, hpShown = 0, 0
    local ringGoal, ringShown = 0, 0
    local spin = 0
    local clock = 0
    local failed = false

    local function applyView()
        local on = l.autoFarmLevel == true or l.autoBoss == true or l.autoChest == true
        cardShell.Visible = not collapsed
        pillShell.Visible = collapsed
        pillOn.Visible = on
        pillOff.Visible = not on
    end

    local function applyPower()
        local on = l.autoFarmLevel == true
        if on then
            powerBtn.BackgroundColor3 = WHITE
            ui.powerHalo.Color = LINE
            ui.powerHalo.Transparency = 0.4
            ui.powerHalo.Thickness = 4
            ui.powerGlyph.set(BLACK, WHITE)
        else
            powerBtn.BackgroundColor3 = PANEL
            ui.powerHalo.Color = LINE
            ui.powerHalo.Transparency = 0
            ui.powerHalo.Thickness = 1
            ui.powerGlyph.set(WHITE, PANEL)
        end
    end

    local function refresh()
        local on = l.autoFarmLevel == true or l.autoBoss == true or l.autoChest == true
        local level = math.floor(tonumber(aj.level) or 1)
        local now = os.clock()
        if baseLevel == nil and (aj.statsCache ~= nil or (now - startClock) > 4) then
            baseLevel = level
        end
        local gain = math.max(0, level - (baseLevel or level))

        local curReq, nextReq, nextMob = questTier(level)
        if nextReq then
            ringGoal = math.clamp((level - curReq) / (nextReq - curReq), 0, 1)
        else
            ringGoal = 1
        end

        local name = aj.target
        if not name then
            if (now - fallbackClock) >= 1.5 then
                fallbackClock = now
                local ok, entry = pcall(bl, level)
                fallbackMob = (ok and entry) and entry.mob or nil
            end
            name = fallbackMob
        end
        local island = name and islandOf(name) or nil
        local hp = aj.targetHp
        hpGoal = (on and hp) and hp or 0

        local status = tostring(aj.statusText or "")
        ui.title.Text = l.autoFarmLevel and "Farming"
            or (l.autoBoss and "Boss Hunt")
            or (l.autoChest and "Collecting Chests")
            or "Paused"
        if string.sub(status, 1, 10) == "Second Sea" or string.sub(status, 1, 9) == "Auto Boss" then
            ui.subtitle.Text = status
        elseif not l.autoFarmLevel and l.autoChest then
            ui.subtitle.Text = "Auto Chest"
        else
            ui.subtitle.Text = "Auto Farm Level"
        end
        ui.timer.Text = formatClock(farmSeconds)
        ui.levelNumber.Text = tostring(level)
        ui.targetName.Text = name or "No target"
        ui.targetInfo.Text = (island and (island .. DOT) or "") .. seaLabel()

        if on and hp then
            ui.hpText.Text = string.format("HP %d%%", math.floor(hp * 100 + 0.5))
        else
            ui.hpText.Text = "HP --"
        end

        local dist = aj.targetDist
        if on and dist then
            local mode = tostring(aj.attackMode or "-")
            ui.distText.Text = string.format("%d studs", math.floor(dist + 0.5)) .. ((mode ~= "-") and (DOT .. "attack " .. mode) or "")
        else
            ui.distText.Text = on and "searching" or "idle"
        end

        if nextReq then
            local left = math.floor(nextReq - level)
            ui.questText.Text = string.format("%d %s left", left, left == 1 and "level" or "levels") .. ARROW .. tostring(nextMob)
        else
            ui.questText.Text = "Final quest tier reached"
        end
        ui.gainText.Text = "+" .. tostring(gain) .. " lv"

        ui.miniLevel.Text = tostring(level)
        ui.miniName.Text = name or "No target"
        ui.offLevel.Text = "Lv." .. tostring(level)

        refreshBuso()
        refreshKen()
        refreshAfk()
        refreshBoss()
        refreshChest()
        refreshQuest()
        applyPower()
        applyView()
    end

    local function setFarm(value)
        l.autoFarmLevel = value and true or false
        if not l.autoFarmLevel then
            dq(h.Character, false)
        end
        refresh()
        m(l.autoFarmLevel and "Farming started" or "Farming paused", "Auto Farm Level", 2, l.autoFarmLevel and "ON" or "OFF")
    end

    powerBtn.Activated:Connect(function()
        setFarm(not l.autoFarmLevel)
    end)
    pillOff.Activated:Connect(function()
        setFarm(true)
    end)
    collapseBtn.Activated:Connect(function()
        collapsed = true
        applyView()
    end)
    pillOn.Activated:Connect(function()
        collapsed = false
        applyView()
    end)

    table.insert(aj.conns, d.InputBegan:Connect(function(input, processed)
        if processed or not aj.alive then return end
        if input.KeyCode == Enum.KeyCode.RightControl then
            setFarm(not l.autoFarmLevel)
        end
    end))

    local dragging, dragStart, dragOrigin = false, nil, nil
    handle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            dragOrigin = cardShell.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then dragging = false end
            end)
        end
    end)
    table.insert(aj.conns, d.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            cardShell.Position = UDim2.new(dragOrigin.X.Scale, dragOrigin.X.Offset + delta.X, dragOrigin.Y.Scale, dragOrigin.Y.Offset + delta.Y)
        end
    end))

    table.insert(aj.conns, b.RenderStepped:Connect(function(dt)
        if not aj.alive then return end
        clock = clock + dt
        spin = (spin + dt * 40) % 360
        for _, grad in ipairs(chromeGradients) do
            grad.Rotation = spin
        end
        local on = l.autoFarmLevel == true or l.autoBoss == true or l.autoChest == true
        if on then
            farmSeconds = farmSeconds + dt
        end
        local alpha = math.clamp(dt * 8, 0, 1)
        hpShown = hpShown + (hpGoal - hpShown) * alpha
        ringShown = ringShown + (ringGoal - ringShown) * alpha
        if collapsed then
            ui.miniFill.Size = UDim2.fromScale(math.clamp(hpShown, 0, 1), 1)
            ui.miniRing.set(ringShown)
            for idx, bar in ipairs(eqBars) do
                local height = 6
                if on then
                    height = 6 + 18 * (0.5 + 0.5 * math.sin(clock * eqSpeed[idx] + eqPhase[idx]))
                end
                bar.Size = UDim2.fromOffset(4, height)
            end
        else
            ui.hpFill.Size = UDim2.fromScale(math.clamp(hpShown, 0, 1), 1)
            ui.levelRing.set(ringShown)
        end
    end))

    refresh()
    ui.levelRing.set(ringGoal)
    ui.miniRing.set(ringGoal)
    ringShown = ringGoal

    task.spawn(function()
        while aj.alive do
            local ok, err = pcall(refresh)
            if not ok and not failed then
                failed = true
                warn("[AutoFarm] HUD refresh error: " .. tostring(err))
            end
            task.wait(0.2)
        end
    end)
end

buildHud()

do
    local po = (getgenv and getgenv()) or _G
    po.__alState = aj
    po.__alCleanup = function()
        aj.alive = false
        l.autoFarmLevel = false
        l.autoBoss = false
        l.autoChest = false
        l.autoQuest = false
        dq(h.Character, false)
        for pp, pq in ipairs(aj.conns) do
            pcall(function() pq:Disconnect() end)
        end
        table.clear(aj.conns)
        toastFn = nil
        pcall(function() oy:Destroy() end)
        po.__alCleanup = nil
    end
end

m("Auto Farm Level", "Loaded - farming started. RightControl toggles it on and off", 4, "A")
