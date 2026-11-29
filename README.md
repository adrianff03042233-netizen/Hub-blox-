getgenv().VH = (getgenv().VH or "") .. [==[
local store = {}
local function espClear()
    for o, d in next, store do if d.h then d.h:Destroy() end; if d.b then d.b:Destroy() end end
    store = {}
end
local function partOf(m)
    if m:IsA("BasePart") then return m end
    return m:FindFirstChild("HumanoidRootPart") or m:FindFirstChildWhichIsA("BasePart")
end
local function espApply(o, col, txt)
    local host = o
    if not (o:IsA("Model") or o:IsA("BasePart")) then host = partOf(o) end
    if not host then return end
    local d = store[o]
    if not d then
        local h = Instance.new("Highlight")
        h.FillColor = col; h.OutlineColor = col; h.FillTransparency = 0.7; h.OutlineTransparency = 0
        h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop; h.Parent = host
        local b = Instance.new("BillboardGui")
        b.Size = UDim2.fromOffset(160,26); b.StudsOffset = Vector3.new(0,3.4,0); b.AlwaysOnTop = true; b.MaxDistance = 1200
        local l = Instance.new("TextLabel")
        l.Size = UDim2.fromScale(1,1); l.BackgroundTransparency = 1; l.Font = Enum.Font.GothamBold
        l.TextSize = 12; l.TextColor3 = col; l.TextStrokeTransparency = 0.35; l.Text = txt; l.Parent = b
        b.Parent = host
        d = {h=h, b=b, l=l}; store[o] = d
    end
    d.l.Text = txt
end
task.spawn(function()
    while task.wait(0.35) do
        if S.Destroyed then break end
        if not (ESP.Players or ESP.Mobs or ESP.Fruits or ESP.Chests) then
            if next(store) then espClear() end
            continue
        end
        pcall(function()
            local r = hrp(); if not r then return end
            local seen = {}
            local function hd(o, c, t)
                local p = partOf(o); if not p then return end
                seen[o] = true
                if ESP.Dist then t = t .. " [" .. math.floor((p.Position - r.Position).Magnitude) .. "m]" end
                espApply(o, c, t)
            end
            if ESP.Players then
                for _, pl in next, P:GetPlayers() do
                    if pl ~= LP and pl.Character then hd(pl.Character, Color3.fromRGB(0,190,255), pl.Name) end
                end
            end
            if ESP.Mobs then
                local e = workspace:FindFirstChild("Enemies")
                if e then for _, m in next, e:GetChildren() do
                    local mh = m:FindFirstChildOfClass("Humanoid")
                    if mh and mh.Health > 0 then hd(m, Color3.fromRGB(255,90,90), m.Name) end
                end end
            end
            if ESP.Fruits then for _, f in next, scanFruits() do hd(f, Color3.fromRGB(255,220,0), f.Name) end end
            if ESP.Chests then for _, c in next, scanChests() do hd(c, Color3.fromRGB(120,255,120), "Chest") end end
            for o, d in next, store do
                if not seen[o] then
                    if d.h then d.h:Destroy() end
                    if d.b then d.b:Destroy() end
                    store[o] = nil
                end
            end
        end)
    end
end)
]==]
getgenv().VH_P = (getgenv().VH_P or 0) + 1
print("VH parte " .. getgenv().VH_P .. " | " .. #getgenv().VH .. " bytes")
