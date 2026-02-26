-- ╔══════════════════════════════════════════════════════╗
-- ║         COMBAT CORE V4  —  LocalScript              ║
-- ║  StarterPlayer > StarterPlayerScripts               ║
-- ╚══════════════════════════════════════════════════════╝

local Players          = game:GetService("Players")
local RunService       = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService     = game:GetService("TweenService")
local VIM              = game:GetService("VirtualInputManager")

local LP     = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- ══════════════════════════════════════
--  COULEURS
-- ══════════════════════════════════════
local C = {
    GREEN      = Color3.fromRGB(0, 255, 65),
    GREEN_DIM  = Color3.fromRGB(0, 160, 40),
    GREEN_DARK = Color3.fromRGB(0, 50, 12),
    BG         = Color3.fromRGB(5, 10, 5),
    BG2        = Color3.fromRGB(8, 16, 8),
    CARD       = Color3.fromRGB(10, 22, 10),
    BORDER     = Color3.fromRGB(0, 100, 25),
    WHITE      = Color3.fromRGB(210, 255, 210),
    GREY       = Color3.fromRGB(80, 130, 80),
    RED        = Color3.fromRGB(255, 50, 50),
}

-- ══════════════════════════════════════
--  CONFIG
-- ══════════════════════════════════════
local CONFIG = {
    ESP_ENABLED     = true,
    ESP_3D          = true,
    ESP_SKELETON    = true,
    ESP_SHOW_HP     = true,
    ESP_SHOW_NAME   = true,
    ESP_SHOW_DIST   = true,
    ESP_MAX_DIST    = 500,
    ESP_COLOR_ENEMY = Color3.fromRGB(0, 255, 65),
    ESP_COLOR_TEAM  = Color3.fromRGB(0, 180, 255),

    AIM_ENABLED     = true,
    AIM_FOV         = 130,
    AIM_SMOOTH      = 1.33,
    AIM_TARGET      = "Head",
    SHOW_FOV        = true,

    SILENT_ENABLED  = false,

    AUTO_SHOOT      = false,
    AUTO_PART       = "Head",
    CONFIRM_TIME    = 0.6,
    GUI_SCALE       = 1.0,
}

-- ══════════════════════════════════════
--  DÉTECTION DEVICE
-- ══════════════════════════════════════
local DEVICE = "PC"
if UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled then
    DEVICE = "MOBILE"
elseif UserInputService.GamepadEnabled and not UserInputService.KeyboardEnabled then
    DEVICE = "CONTROLLER"
end

local IS_MOBILE     = DEVICE == "MOBILE"
local IS_CONTROLLER = DEVICE == "CONTROLLER"

-- Sur mobile les boutons sont plus grands
local BTN_SIZE   = IS_MOBILE and 52 or 34
local TEXT_SIZE  = IS_MOBILE and 13 or 11
local PANEL_W    = IS_MOBILE and 290 or 240
-- ══════════════════════════════════════
local BODY_PARTS = {
    "Head",
    "Torso", "UpperTorso", "LowerTorso",
    "Left Arm", "Right Arm",
    "LeftUpperArm", "RightUpperArm",
    "Left Leg", "Right Leg",
    "LeftUpperLeg", "RightUpperLeg",
}

local PART_ALT = {
    ["UpperTorso"]    = "Torso",
    ["Torso"]         = "UpperTorso",
    ["Left Arm"]      = "LeftUpperArm",
    ["LeftUpperArm"]  = "Left Arm",
    ["Right Arm"]     = "RightUpperArm",
    ["RightUpperArm"] = "Right Arm",
    ["Left Leg"]      = "LeftUpperLeg",
    ["LeftUpperLeg"]  = "Left Leg",
    ["Right Leg"]     = "RightUpperLeg",
    ["RightUpperLeg"] = "Right Leg",
}

local SKELETON = {
    {"Head","UpperTorso"}, {"Head","Torso"},
    {"UpperTorso","LowerTorso"}, {"Torso","LowerTorso"},
    {"LowerTorso","LeftUpperLeg"}, {"LowerTorso","RightUpperLeg"},
    {"LowerTorso","Left Leg"}, {"LowerTorso","Right Leg"},
    {"LeftUpperLeg","LeftLowerLeg"}, {"RightUpperLeg","RightLowerLeg"},
    {"UpperTorso","LeftUpperArm"}, {"UpperTorso","RightUpperArm"},
    {"Torso","Left Arm"}, {"Torso","Right Arm"},
    {"LeftUpperArm","LeftLowerArm"}, {"RightUpperArm","RightLowerArm"},
}

-- ══════════════════════════════════════
--  UTILITAIRES
-- ══════════════════════════════════════
local function tw(obj, props, t, sty, dir)
    TweenService:Create(obj,
        TweenInfo.new(t or 0.25, sty or Enum.EasingStyle.Quart, dir or Enum.EasingDirection.Out),
        props):Play()
end

local function corner(obj, r)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, r or 8)
    c.Parent = obj
end

local function stroke(obj, col, thick)
    local s = Instance.new("UIStroke")
    s.Color = col; s.Thickness = thick or 1; s.Parent = obj
end

local function w2s(pos)
    local v, on = Camera:WorldToViewportPoint(pos)
    return Vector2.new(v.X, v.Y), on, v.Z
end

local function isEnemy(p)
    if p == LP then return false end
    -- Méthode 1 : Team standard Roblox
    if LP.Team ~= nil and p.Team ~= nil then
        return p.Team ~= LP.Team
    end
    -- Méthode 2 : TeamColor
    if LP.TeamColor and p.TeamColor then
        -- TeamColor par défaut = White (BrickColor.new("White"))
        -- si les 2 ont White = pas de team → tous ennemis
        local neutral = BrickColor.new("White")
        if LP.TeamColor ~= neutral or p.TeamColor ~= neutral then
            return p.TeamColor ~= LP.TeamColor
        end
    end
    -- Méthode 3 : Tag dans le perso
    local mc = LP.Character
    local pc = p.Character
    if mc and pc then
        local mt = mc:FindFirstChild("Team") or mc:FindFirstChild("TeamName")
        local pt = pc:FindFirstChild("Team")  or pc:FindFirstChild("TeamName")
        if mt and pt then return mt.Value ~= pt.Value end
    end
    -- Pas de système d'équipe → tout le monde est ennemi
    return true
end

local function getDist(p)
    local c = p.Character; local m = LP.Character
    if not c or not m then return math.huge end
    local r1 = c:FindFirstChild("HumanoidRootPart")
    local r2 = m:FindFirstChild("HumanoidRootPart")
    if not r1 or not r2 then return math.huge end
    return (r1.Position - r2.Position).Magnitude
end

local function findPart(char, name)
    return char:FindFirstChild(name)
        or char:FindFirstChild(PART_ALT[name] or "")
        or char:FindFirstChild("HumanoidRootPart")
end

-- ══════════════════════════════════════
--  GUI ROOT
-- ══════════════════════════════════════
local SG = Instance.new("ScreenGui")
SG.Name           = "CombatCoreV4"
SG.ResetOnSpawn   = false
SG.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
SG.IgnoreGuiInset = true
SG.Parent         = LP.PlayerGui

local ESPCanvas = Instance.new("Frame")
ESPCanvas.Size = UDim2.new(1,0,1,0)
ESPCanvas.BackgroundTransparency = 1
ESPCanvas.ZIndex = 1; ESPCanvas.Parent = SG

-- ══════════════════════════════════════
--  FOV
-- ══════════════════════════════════════
local FOVFrame = Instance.new("Frame")
FOVFrame.Size = UDim2.new(0, CONFIG.AIM_FOV*2, 0, CONFIG.AIM_FOV*2)
FOVFrame.AnchorPoint = Vector2.new(0.5,0.5)
FOVFrame.Position = UDim2.new(0.5,0,0.5,0)
FOVFrame.BackgroundTransparency = 1
FOVFrame.ZIndex = 10; FOVFrame.Parent = SG
corner(FOVFrame, 999)
stroke(FOVFrame, C.GREEN, 1)
FOVFrame:FindFirstChildOfClass("UIStroke").Transparency = 0.55

-- ══════════════════════════════════════
--  ÉCRAN INTRO
-- ══════════════════════════════════════
local Intro = Instance.new("Frame")
Intro.Size = UDim2.new(1,0,1,0)
Intro.BackgroundColor3 = Color3.fromRGB(0,0,0)
Intro.ZIndex = 200; Intro.Parent = SG

-- Étoiles
local stars = {}
for i = 1, 50 do
    local s = Instance.new("Frame")
    local sz = math.random(1,3)
    s.Size = UDim2.new(0,sz,0,sz)
    s.Position = UDim2.new(math.random()*0.98,0,math.random()*0.98,0)
    s.BackgroundColor3 = math.random()>0.5 and C.GREEN or Color3.fromRGB(200,255,200)
    s.BackgroundTransparency = 0.5
    s.ZIndex = 201; s.Parent = Intro
    corner(s, 999)
    table.insert(stars, {f=s, sp=math.random()*1.5+0.5, ph=math.random()*6.28})
end

-- Anneau
local Ring = Instance.new("Frame")
Ring.Size = UDim2.new(0,260,0,260)
Ring.AnchorPoint = Vector2.new(0.5,0.5)
Ring.Position = UDim2.new(0.5,0,0.5,0)
Ring.BackgroundTransparency = 1
Ring.ZIndex = 202; Ring.Parent = Intro
corner(Ring, 999)
local rs = Instance.new("UIStroke"); rs.Color=C.GREEN; rs.Thickness=1; rs.Transparency=0.5; rs.Parent=Ring

-- Étoile centrale
local StarIcon = Instance.new("TextLabel")
StarIcon.Size = UDim2.new(0,100,0,100)
StarIcon.AnchorPoint = Vector2.new(0.5,0.5)
StarIcon.Position = UDim2.new(0.5,0,0.5,-30)
StarIcon.BackgroundTransparency = 1
StarIcon.Text = "✦"
StarIcon.TextColor3 = C.GREEN
StarIcon.TextSize = 72; StarIcon.Font = Enum.Font.GothamBlack
StarIcon.TextTransparency = 1
StarIcon.ZIndex = 204; StarIcon.Parent = Intro

-- Titre
local ITitle = Instance.new("TextLabel")
ITitle.Size = UDim2.new(0,460,0,46)
ITitle.AnchorPoint = Vector2.new(0.5,0.5)
ITitle.Position = UDim2.new(0.5,0,0.5,46)
ITitle.BackgroundTransparency = 1
ITitle.Text = "BEST QUALITY"
ITitle.TextColor3 = C.GREEN
ITitle.TextSize = 36; ITitle.Font = Enum.Font.GothamBlack
ITitle.TextTransparency = 1
ITitle.TextXAlignment = Enum.TextXAlignment.Center
ITitle.ZIndex = 204; ITitle.Parent = Intro

-- Sous-titre
local ISub = Instance.new("TextLabel")
ISub.Size = UDim2.new(0,460,0,24)
ISub.AnchorPoint = Vector2.new(0.5,0.5)
ISub.Position = UDim2.new(0.5,0,0.5,80)
ISub.BackgroundTransparency = 1
ISub.Text = "DEVELOPER DEVOTED  ·  v4.0"
ISub.TextColor3 = C.GREEN_DIM
ISub.TextSize = 13; ISub.Font = Enum.Font.Code
ISub.TextTransparency = 1
ISub.TextXAlignment = Enum.TextXAlignment.Center
ISub.ZIndex = 204; ISub.Parent = Intro

-- Barre chargement
local LBg = Instance.new("Frame")
LBg.Size = UDim2.new(0,280,0,3)
LBg.AnchorPoint = Vector2.new(0.5,0.5)
LBg.Position = UDim2.new(0.5,0,0.5,108)
LBg.BackgroundColor3 = Color3.fromRGB(0,35,8)
LBg.ZIndex = 204; LBg.Parent = Intro; corner(LBg,999)

local LFill = Instance.new("Frame")
LFill.Size = UDim2.new(0,0,1,0)
LFill.BackgroundColor3 = C.GREEN
LFill.ZIndex = 205; LFill.Parent = LBg; corner(LFill,999)

local LTxt = Instance.new("TextLabel")
LTxt.Size = UDim2.new(0,280,0,18)
LTxt.AnchorPoint = Vector2.new(0.5,0.5)
LTxt.Position = UDim2.new(0.5,0,0.5,124)
LTxt.BackgroundTransparency = 1
LTxt.Text = "[ INIT... ]"
LTxt.TextColor3 = C.GREEN_DIM
LTxt.TextSize = 10; LTxt.Font = Enum.Font.Code
LTxt.TextTransparency = 1
LTxt.TextXAlignment = Enum.TextXAlignment.Center
LTxt.ZIndex = 204; LTxt.Parent = Intro

-- Animation intro
local starAngle = 0
local ringAngle = 0
local introRunning = true
RunService.RenderStepped:Connect(function(dt)
    if not introRunning then return end
    local t = tick()
    starAngle = starAngle + dt * 80
    ringAngle = ringAngle + dt * 25
    StarIcon.Rotation = starAngle
    Ring.Rotation = ringAngle
    for _,s in ipairs(stars) do
        s.f.BackgroundTransparency = 0.2 + math.sin(t * s.sp + s.ph) * 0.4
    end
end)

local function runIntro(cb)
    task.wait(0.4)
    tw(StarIcon, {TextTransparency=0}, 0.5)
    tw(Ring, {}, 0.3)
    task.wait(0.4)
    tw(ITitle, {TextTransparency=0}, 0.45)
    task.wait(0.2)
    tw(ISub, {TextTransparency=0}, 0.35)
    tw(LTxt, {TextTransparency=0}, 0.3)

    local steps = {
        {0.2, "[ ESP... ]"},
        {0.4, "[ AIMBOT... ]"},
        {0.6, "[ SILENT AIM... ]"},
        {0.8, "[ AUTO-SHOOT... ]"},
        {1.0, "[ "..DEVICE.." READY ]"},
    }
    for _,s in ipairs(steps) do
        task.wait(0.3)
        tw(LFill, {Size=UDim2.new(s[1],0,1,0)}, 0.24)
        LTxt.Text = s[2]
    end

    task.wait(0.5)
    tw(StarIcon, {TextSize=130, TextTransparency=1}, 0.35, Enum.EasingStyle.Back)
    tw(ITitle,   {TextTransparency=1}, 0.3)
    tw(ISub,     {TextTransparency=1}, 0.3)
    tw(LTxt,     {TextTransparency=1}, 0.2)
    tw(LBg,      {BackgroundTransparency=1}, 0.2)
    tw(Intro,    {BackgroundTransparency=1}, 0.4)
    task.wait(0.45)
    introRunning = false
    Intro.Visible = false
    if cb then cb() end
end

-- ══════════════════════════════════════
--  PANEL
-- ══════════════════════════════════════
local Panel = Instance.new("Frame")
Panel.Size = UDim2.new(0, PANEL_W, 0, 10)
Panel.AnchorPoint = Vector2.new(0.5,0.5)
Panel.Position = UDim2.new(0.5,0,0.5,0)
Panel.BackgroundColor3 = C.BG
Panel.BackgroundTransparency = 0.05
Panel.ZIndex = 20; Panel.Visible = false; Panel.Parent = SG
corner(Panel,6); stroke(Panel,C.GREEN,1)
Panel:FindFirstChildOfClass("UIStroke").Transparency = 0.4

local pGrad = Instance.new("UIGradient")
pGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0,C.BG2),
    ColorSequenceKeypoint.new(1,C.BG),
})
pGrad.Rotation=90; pGrad.Parent=Panel

-- TopBar
local TopBar = Instance.new("Frame")
TopBar.Size = UDim2.new(1,0,0,42)
TopBar.BackgroundColor3 = C.BG2
TopBar.ZIndex = 21; TopBar.Parent = Panel
corner(TopBar,6); stroke(TopBar,C.BORDER,1)

local TBStar = Instance.new("TextLabel")
TBStar.Size=UDim2.new(0,28,1,0); TBStar.Position=UDim2.new(0,8,0,0)
TBStar.BackgroundTransparency=1; TBStar.Text="✦"
TBStar.TextColor3=C.GREEN; TBStar.TextSize=18
TBStar.Font=Enum.Font.GothamBlack; TBStar.ZIndex=22; TBStar.Parent=TopBar

local TBTitle = Instance.new("TextLabel")
TBTitle.Size=UDim2.new(1,-90,0,22); TBTitle.Position=UDim2.new(0,36,0,4)
TBTitle.BackgroundTransparency=1; TBTitle.Text="COMBAT CORE v4"
TBTitle.TextColor3=C.GREEN; TBTitle.TextSize=13
TBTitle.Font=Enum.Font.GothamBlack
TBTitle.TextXAlignment=Enum.TextXAlignment.Left
TBTitle.ZIndex=22; TBTitle.Parent=TopBar

local TBSub = Instance.new("TextLabel")
TBSub.Size=UDim2.new(1,-90,0,13); TBSub.Position=UDim2.new(0,36,0,26)
TBSub.BackgroundTransparency=1; TBSub.Text="BEST QUALITY  ·  DEVELOPER DEVOTED"
TBSub.TextColor3=C.GREEN_DIM; TBSub.TextSize=8
TBSub.Font=Enum.Font.Code
TBSub.TextXAlignment=Enum.TextXAlignment.Left
TBSub.ZIndex=22; TBSub.Parent=TopBar

-- Bouton retour ←
local BackBtn = Instance.new("TextButton")
BackBtn.Size=UDim2.new(0,26,0,20); BackBtn.Position=UDim2.new(1,-32,0.5,-10)
BackBtn.BackgroundColor3=C.GREEN_DARK
BackBtn.Text="←"; BackBtn.TextColor3=C.GREEN; BackBtn.TextSize=14
BackBtn.Font=Enum.Font.GothamBold; BackBtn.ZIndex=23; BackBtn.Parent=TopBar
corner(BackBtn,4); stroke(BackBtn,C.GREEN,1)

-- Draggable
local dragging, dragStart, startPos = false, nil, nil
TopBar.InputBegan:Connect(function(inp)
    if inp.UserInputType==Enum.UserInputType.MouseButton1
    or inp.UserInputType==Enum.UserInputType.Touch then
        dragging=true; dragStart=inp.Position; startPos=Panel.Position
    end
end)
TopBar.InputEnded:Connect(function(inp)
    if inp.UserInputType==Enum.UserInputType.MouseButton1
    or inp.UserInputType==Enum.UserInputType.Touch then
        dragging=false
    end
end)
UserInputService.InputChanged:Connect(function(inp)
    if not dragging then return end
    if inp.UserInputType==Enum.UserInputType.MouseMovement
    or inp.UserInputType==Enum.UserInputType.Touch then
        if dragStart and startPos then
            local d = inp.Position - dragStart
            Panel.Position = UDim2.new(
                startPos.X.Scale, startPos.X.Offset+d.X,
                startPos.Y.Scale, startPos.Y.Offset+d.Y)
        end
    end
end)

-- ══════════════════════════════════════
--  COMPOSANTS PANEL
-- ══════════════════════════════════════
local function mkSep(y)
    local s=Instance.new("Frame")
    s.Size=UDim2.new(1,-16,0,1); s.Position=UDim2.new(0,8,0,y)
    s.BackgroundColor3=C.GREEN_DARK; s.ZIndex=21; s.Parent=Panel
end

local function mkSection(y, txt)
    local l=Instance.new("TextLabel")
    l.Size=UDim2.new(1,-16,0,16); l.Position=UDim2.new(0,8,0,y)
    l.BackgroundTransparency=1; l.Text="// "..txt
    l.TextColor3=C.GREEN_DIM; l.TextSize=9; l.Font=Enum.Font.Code
    l.TextXAlignment=Enum.TextXAlignment.Left
    l.ZIndex=22; l.Parent=Panel
end

local function mkToggle(y, lbl, state, cb)
    local card=Instance.new("Frame")
    card.Size=UDim2.new(1,-16,0,BTN_SIZE); card.Position=UDim2.new(0,8,0,y)
    card.BackgroundColor3=C.CARD; card.ZIndex=21; card.Parent=Panel
    corner(card,4); stroke(card,C.BORDER,1)

    local bar=Instance.new("Frame")
    bar.Size=UDim2.new(0,2,0,22); bar.Position=UDim2.new(0,0,0.5,-11)
    bar.BackgroundColor3=state and C.GREEN or C.BORDER
    bar.ZIndex=22; bar.Parent=card

    local t=Instance.new("TextLabel")
    t.Size=UDim2.new(1,-56,1,0); t.Position=UDim2.new(0,10,0,0)
    t.BackgroundTransparency=1; t.Text=lbl
    t.TextColor3=C.WHITE; t.TextSize=TEXT_SIZE; t.Font=Enum.Font.Code
    t.TextXAlignment=Enum.TextXAlignment.Left
    t.ZIndex=22; t.Parent=card

    local bg=Instance.new("Frame")
    bg.Size=UDim2.new(0,36,0,18); bg.Position=UDim2.new(1,-46,0.5,-9)
    bg.BackgroundColor3=state and C.GREEN or Color3.fromRGB(25,25,25)
    bg.ZIndex=22; bg.Parent=card; corner(bg,999)

    local dot=Instance.new("Frame")
    dot.Size=UDim2.new(0,14,0,14)
    dot.Position=state and UDim2.new(1,-16,0.5,-7) or UDim2.new(0,2,0.5,-7)
    dot.BackgroundColor3=state and C.BG or C.GREY
    dot.ZIndex=23; dot.Parent=bg; corner(dot,999)

    local cur=state
    card.InputBegan:Connect(function(inp)
        if inp.UserInputType==Enum.UserInputType.MouseButton1
        or inp.UserInputType==Enum.UserInputType.Touch then
            cur=not cur
            tw(bg,{BackgroundColor3=cur and C.GREEN or Color3.fromRGB(25,25,25)},0.15)
            tw(dot,{Position=cur and UDim2.new(1,-16,0.5,-7) or UDim2.new(0,2,0.5,-7),
                    BackgroundColor3=cur and C.BG or C.GREY},0.15)
            tw(bar,{BackgroundColor3=cur and C.GREEN or C.BORDER},0.15)
            cb(cur)
        end
    end)
end

local function mkPartBtn(y, lbl, val, cb)
    local card=Instance.new("Frame")
    card.Size=UDim2.new(1,-16,0,BTN_SIZE); card.Position=UDim2.new(0,8,0,y)
    card.BackgroundColor3=C.CARD; card.ZIndex=21; card.Parent=Panel
    corner(card,4); stroke(card,C.BORDER,1)

    local l=Instance.new("TextLabel")
    l.Size=UDim2.new(0.5,0,1,0); l.Position=UDim2.new(0,10,0,0)
    l.BackgroundTransparency=1; l.Text=lbl
    l.TextColor3=C.GREY; l.TextSize=10; l.Font=Enum.Font.Code
    l.TextXAlignment=Enum.TextXAlignment.Left; l.ZIndex=22; l.Parent=card

    local vbtn=Instance.new("TextButton")
    vbtn.Size=UDim2.new(0.46,-4,0,22); vbtn.Position=UDim2.new(0.54,0,0.5,-11)
    vbtn.BackgroundColor3=C.GREEN_DARK; vbtn.Text=""
    vbtn.ZIndex=22; vbtn.Parent=card; corner(vbtn,4); stroke(vbtn,C.GREEN,1)

    local vl=Instance.new("TextLabel")
    vl.Size=UDim2.new(1,-18,1,0); vl.Position=UDim2.new(0,6,0,0)
    vl.BackgroundTransparency=1; vl.Text=val
    vl.TextColor3=C.GREEN; vl.TextSize=10; vl.Font=Enum.Font.Code
    vl.TextXAlignment=Enum.TextXAlignment.Left; vl.ZIndex=23; vl.Parent=vbtn

    local arr=Instance.new("TextLabel")
    arr.Size=UDim2.new(0,14,1,0); arr.Position=UDim2.new(1,-16,0,0)
    arr.BackgroundTransparency=1; arr.Text="▾"
    arr.TextColor3=C.GREEN; arr.TextSize=11
    arr.Font=Enum.Font.GothamBold; arr.ZIndex=23; arr.Parent=vbtn

    local idx=1
    for i,v in ipairs(BODY_PARTS) do if v==val then idx=i end end

    vbtn.MouseButton1Click:Connect(function()
        idx=idx%#BODY_PARTS+1
        vl.Text=BODY_PARTS[idx]
        cb(BODY_PARTS[idx])
    end)
    vbtn.Activated:Connect(function()
        idx=idx%#BODY_PARTS+1
        vl.Text=BODY_PARTS[idx]
        cb(BODY_PARTS[idx])
    end)
end

local function mkScaleBar(y)
    local card=Instance.new("Frame")
    card.Size=UDim2.new(1,-16,0,BTN_SIZE); card.Position=UDim2.new(0,8,0,y)
    card.BackgroundColor3=C.CARD; card.ZIndex=21; card.Parent=Panel
    corner(card,4); stroke(card,C.BORDER,1)

    local l=Instance.new("TextLabel")
    l.Size=UDim2.new(0.44,0,1,0); l.Position=UDim2.new(0,10,0,0)
    l.BackgroundTransparency=1; l.Text="GUI SIZE"
    l.TextColor3=C.GREY; l.TextSize=10; l.Font=Enum.Font.Code
    l.TextXAlignment=Enum.TextXAlignment.Left; l.ZIndex=22; l.Parent=card

    local scales={0.7,1.0,1.3,1.6}
    local labels={"XS","S","M","L"}
    local btns={}
    for i,sc in ipairs(scales) do
        local b=Instance.new("TextButton")
        b.Size=UDim2.new(0,24,0,22); b.Position=UDim2.new(0.45,(i-1)*27,0.5,-11)
        b.BackgroundColor3=sc==CONFIG.GUI_SCALE and C.GREEN or C.GREEN_DARK
        b.Text=labels[i]; b.TextSize=9; b.Font=Enum.Font.GothamBold
        b.TextColor3=sc==CONFIG.GUI_SCALE and C.BG or C.GREEN
        b.ZIndex=23; b.Parent=card; corner(b,3)
        table.insert(btns,{btn=b,sc=sc})
        b.MouseButton1Click:Connect(function()
            CONFIG.GUI_SCALE=sc
            local w=math.floor(240*sc)
            local h=Panel.AbsoluteSize.Y
            Panel.Size=UDim2.new(0,w,0,math.floor(h*sc/CONFIG.GUI_SCALE))
            for _,pair in ipairs(btns) do
                pair.btn.BackgroundColor3=pair.sc==sc and C.GREEN or C.GREEN_DARK
                pair.btn.TextColor3=pair.sc==sc and C.BG or C.GREEN
            end
        end)
    end
end

-- BUILD PANEL ROWS
local py=48
mkSection(py,"ESP"); py=py+18
mkToggle(py,"ESP 3D",        CONFIG.ESP_3D,       function(v) CONFIG.ESP_3D=v end);      py=py+BTN_SIZE+4
mkToggle(py,"ESP Squelette", CONFIG.ESP_SKELETON, function(v) CONFIG.ESP_SKELETON=v end);py=py+BTN_SIZE+4
mkToggle(py,"Afficher HP",   CONFIG.ESP_SHOW_HP,  function(v) CONFIG.ESP_SHOW_HP=v end); py=py+BTN_SIZE+4
mkSep(py); py=py+8

mkSection(py,"AIMBOT"); py=py+18
mkToggle(py,"Aimbot",        CONFIG.AIM_ENABLED,    function(v) CONFIG.AIM_ENABLED=v end);    py=py+BTN_SIZE+4
mkToggle(py,"Silent Aim",    CONFIG.SILENT_ENABLED, function(v) CONFIG.SILENT_ENABLED=v end); py=py+BTN_SIZE+4
mkToggle(py,"Cercle FOV",    CONFIG.SHOW_FOV,       function(v) CONFIG.SHOW_FOV=v; FOVFrame.Visible=v end); py=py+BTN_SIZE+4
mkPartBtn(py,"VISER",  CONFIG.AIM_TARGET, function(v) CONFIG.AIM_TARGET=v end);   py=py+BTN_SIZE+4
mkSep(py); py=py+8

mkSection(py,"AUTO-SHOOT"); py=py+18
mkToggle(py,"Auto-Shoot",    CONFIG.AUTO_SHOOT, function(v) CONFIG.AUTO_SHOOT=v end); py=py+BTN_SIZE+4
mkPartBtn(py,"PARTIE TIR", CONFIG.AUTO_PART,   function(v) CONFIG.AUTO_PART=v end);  py=py+BTN_SIZE+4
mkSep(py); py=py+8

mkSection(py,"GUI"); py=py+18
mkScaleBar(py); py=py+BTN_SIZE+4

Panel.Size=UDim2.new(0,PANEL_W,0,py+10)

-- ══════════════════════════════════════
--  MENU PRINCIPAL
-- ══════════════════════════════════════
local MenuBG=Instance.new("Frame")
MenuBG.Size=UDim2.new(1,0,1,0)
MenuBG.BackgroundColor3=Color3.fromRGB(0,0,0)
MenuBG.BackgroundTransparency=0.15
MenuBG.ZIndex=150; MenuBG.Visible=false; MenuBG.Parent=SG

local MenuCard=Instance.new("Frame")
MenuCard.Size=UDim2.new(0,290,0,300)
MenuCard.AnchorPoint=Vector2.new(0.5,0.5)
MenuCard.Position=UDim2.new(0.5,0,0.5,0)
MenuCard.BackgroundColor3=C.BG2
MenuCard.ZIndex=152; MenuCard.Parent=MenuBG
corner(MenuCard,8); stroke(MenuCard,C.GREEN,1)

local MLogo=Instance.new("TextLabel")
MLogo.Size=UDim2.new(1,0,0,42); MLogo.Position=UDim2.new(0,0,0,16)
MLogo.BackgroundTransparency=1; MLogo.Text="✦  COMBAT CORE"
MLogo.TextColor3=C.GREEN; MLogo.TextSize=24; MLogo.Font=Enum.Font.GothamBlack
MLogo.TextXAlignment=Enum.TextXAlignment.Center
MLogo.ZIndex=153; MLogo.Parent=MenuCard

local MSub=Instance.new("TextLabel")
MSub.Size=UDim2.new(1,0,0,18); MSub.Position=UDim2.new(0,0,0,58)
MSub.BackgroundTransparency=1; MSub.Text="[ BEST QUALITY  ·  DEVELOPER DEVOTED ]"
MSub.TextColor3=C.GREEN_DIM; MSub.TextSize=9; MSub.Font=Enum.Font.Code
MSub.TextXAlignment=Enum.TextXAlignment.Center
MSub.ZIndex=153; MSub.Parent=MenuCard

local mSep=Instance.new("Frame")
mSep.Size=UDim2.new(0.8,0,0,1); mSep.Position=UDim2.new(0.1,0,0,82)
mSep.BackgroundColor3=C.GREEN_DARK; mSep.ZIndex=153; mSep.Parent=MenuCard

local function mkMenuBtn(y, lbl, fn)
    local btn=Instance.new("TextButton")
    btn.Size=UDim2.new(1,-32,0,46); btn.Position=UDim2.new(0,16,0,y)
    btn.BackgroundColor3=C.CARD; btn.Text=""
    btn.ZIndex=153; btn.Parent=MenuCard
    corner(btn,5); stroke(btn,C.BORDER,1)

    local bar=Instance.new("Frame")
    bar.Size=UDim2.new(0,2,0,28); bar.Position=UDim2.new(0,0,0.5,-14)
    bar.BackgroundColor3=C.GREEN; bar.ZIndex=154; bar.Parent=btn

    local l=Instance.new("TextLabel")
    l.Size=UDim2.new(1,-28,1,0); l.Position=UDim2.new(0,12,0,0)
    l.BackgroundTransparency=1; l.Text=lbl
    l.TextColor3=C.WHITE; l.TextSize=13; l.Font=Enum.Font.Code
    l.TextXAlignment=Enum.TextXAlignment.Left
    l.ZIndex=154; l.Parent=btn

    local arr=Instance.new("TextLabel")
    arr.Size=UDim2.new(0,18,1,0); arr.Position=UDim2.new(1,-22,0,0)
    arr.BackgroundTransparency=1; arr.Text=">"
    arr.TextColor3=C.GREEN; arr.TextSize=14; arr.Font=Enum.Font.GothamBold
    arr.ZIndex=154; arr.Parent=btn

    btn.MouseButton1Click:Connect(fn)
    btn.Activated:Connect(fn)
end

-- Toggle ✦ flottant
local TogBtn=Instance.new("TextButton")
TogBtn.Size=UDim2.new(0,IS_MOBILE and 50 or 30,0,IS_MOBILE and 50 or 30)
TogBtn.Position=UDim2.new(0,12,0,10)
TogBtn.BackgroundColor3=C.BG2; TogBtn.Text="✦"
TogBtn.TextColor3=C.GREEN; TogBtn.TextSize=IS_MOBILE and 22 or 15
TogBtn.Font=Enum.Font.GothamBlack
TogBtn.ZIndex=50; TogBtn.Visible=false; TogBtn.Parent=SG
corner(TogBtn,5); stroke(TogBtn,C.GREEN,1)

-- Bouton aim mobile (maintenir = viser)
local mobileAimBtn = nil
local aimActive = false  -- utilisé sur mobile/manette

if IS_MOBILE then
    mobileAimBtn = Instance.new("TextButton")
    mobileAimBtn.Size = UDim2.new(0,70,0,70)
    mobileAimBtn.AnchorPoint = Vector2.new(1,1)
    mobileAimBtn.Position = UDim2.new(1,-20,1,-120)
    mobileAimBtn.BackgroundColor3 = C.BG2
    mobileAimBtn.Text = "🎯"
    mobileAimBtn.TextSize = 30
    mobileAimBtn.Font = Enum.Font.GothamBold
    mobileAimBtn.ZIndex = 50
    mobileAimBtn.Visible = false
    mobileAimBtn.Parent = SG
    corner(mobileAimBtn, 999)
    stroke(mobileAimBtn, C.GREEN, 2)

    mobileAimBtn.InputBegan:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.Touch then
            aimActive = true
            tw(mobileAimBtn, {BackgroundColor3=Color3.fromRGB(0,60,15)}, 0.1)
        end
    end)
    mobileAimBtn.InputEnded:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.Touch then
            aimActive = false
            tw(mobileAimBtn, {BackgroundColor3=C.BG2}, 0.1)
        end
    end)
end

-- Manette L2
UserInputService.InputBegan:Connect(function(inp, gp)
    if inp.KeyCode == Enum.KeyCode.ButtonL2 then aimActive = true end
end)
UserInputService.InputEnded:Connect(function(inp)
    if inp.KeyCode == Enum.KeyCode.ButtonL2 then aimActive = false end
end)

local panelOpen=false

local function togglePanel()
    panelOpen=not panelOpen
    if panelOpen then
        Panel.Visible=true
        Panel.Position=UDim2.new(0.5,0,0.3,0)
        tw(Panel,{Position=UDim2.new(0.5,0,0.5,0)},0.32,Enum.EasingStyle.Back)
        tw(TogBtn,{BackgroundColor3=Color3.fromRGB(0,55,12)},0.12)
    else
        tw(Panel,{Position=UDim2.new(0.5,0,0.72,0)},0.22)
        tw(TogBtn,{BackgroundColor3=C.BG2},0.12)
        task.spawn(function() task.wait(0.24) if not panelOpen then Panel.Visible=false end end)
    end
end

TogBtn.MouseButton1Click:Connect(togglePanel)
TogBtn.Activated:Connect(togglePanel)

UserInputService.InputBegan:Connect(function(inp,gp)
    if gp then return end
    if inp.KeyCode==Enum.KeyCode.LeftControl
    or inp.KeyCode==Enum.KeyCode.RightControl then
        if TogBtn.Visible then togglePanel() end
    end
end)

BackBtn.MouseButton1Click:Connect(function()
    panelOpen=false
    tw(Panel,{Position=UDim2.new(0.5,0,0.72,0)},0.22)
    task.spawn(function() task.wait(0.24) Panel.Visible=false end)
    MenuBG.Visible=true; MenuBG.BackgroundTransparency=1
    MenuCard.Position=UDim2.new(0.5,0,0.65,0); MenuCard.BackgroundTransparency=1
    tw(MenuBG,{BackgroundTransparency=0.15},0.3)
    tw(MenuCard,{Position=UDim2.new(0.5,0,0.5,0),BackgroundTransparency=0},0.38,Enum.EasingStyle.Back)
end)

local function openGame()
    tw(MenuBG,{BackgroundTransparency=1},0.28)
    task.spawn(function() task.wait(0.3)
        MenuBG.Visible=false
        TogBtn.Visible=true
        if mobileAimBtn then mobileAimBtn.Visible=true end
        panelOpen=true
        Panel.Visible=true
        Panel.Position=UDim2.new(0.5,0,0.3,0)
        tw(Panel,{Position=UDim2.new(0.5,0,0.5,0)},0.35,Enum.EasingStyle.Back)
    end)
end

local function showDiscord()
    local ov=Instance.new("Frame"); ov.Size=UDim2.new(1,0,1,0)
    ov.BackgroundColor3=Color3.new(0,0,0); ov.BackgroundTransparency=0.5
    ov.ZIndex=170; ov.Parent=SG

    local pop=Instance.new("Frame"); pop.Size=UDim2.new(0,290,0,190)
    pop.AnchorPoint=Vector2.new(0.5,0.5); pop.Position=UDim2.new(0.5,0,0.5,0)
    pop.BackgroundColor3=C.BG2; pop.ZIndex=171; pop.Parent=SG
    corner(pop,8); stroke(pop,C.GREEN,1)

    local icon=Instance.new("TextLabel"); icon.Size=UDim2.new(1,0,0,38); icon.Position=UDim2.new(0,0,0,10)
    icon.BackgroundTransparency=1; icon.Text="💬  DISCORD / AIDE"
    icon.TextColor3=C.GREEN; icon.TextSize=15; icon.Font=Enum.Font.GothamBlack
    icon.TextXAlignment=Enum.TextXAlignment.Center; icon.ZIndex=172; icon.Parent=pop

    local msg=Instance.new("TextLabel"); msg.Size=UDim2.new(1,-20,0,36); msg.Position=UDim2.new(0,10,0,54)
    msg.BackgroundTransparency=1
    msg.Text="Problème avec le script ?\nContacte le créateur sur Discord :"
    msg.TextColor3=C.GREY; msg.TextSize=12; msg.Font=Enum.Font.Gotham
    msg.TextWrapped=true; msg.TextXAlignment=Enum.TextXAlignment.Center
    msg.ZIndex=172; msg.Parent=pop

    local codeBg=Instance.new("Frame"); codeBg.Size=UDim2.new(1,-20,0,42); codeBg.Position=UDim2.new(0,10,0,96)
    codeBg.BackgroundColor3=C.GREEN_DARK; codeBg.ZIndex=172; codeBg.Parent=pop; corner(codeBg,6); stroke(codeBg,C.GREEN,1)

    local code=Instance.new("TextLabel"); code.Size=UDim2.new(1,0,0,24); code.Position=UDim2.new(0,0,0,4)
    code.BackgroundTransparency=1; code.Text="ban005357"
    code.TextColor3=C.GREEN; code.TextSize=20; code.Font=Enum.Font.GothamBlack
    code.TextXAlignment=Enum.TextXAlignment.Center; code.ZIndex=173; code.Parent=codeBg

    local sub=Instance.new("TextLabel"); sub.Size=UDim2.new(1,0,0,13); sub.Position=UDim2.new(0,0,0,26)
    sub.BackgroundTransparency=1; sub.Text="Créateur du script"
    sub.TextColor3=C.GREEN_DIM; sub.TextSize=9; sub.Font=Enum.Font.Code
    sub.TextXAlignment=Enum.TextXAlignment.Center; sub.ZIndex=173; sub.Parent=codeBg

    local closeBtn=Instance.new("TextButton"); closeBtn.Size=UDim2.new(1,-20,0,26); closeBtn.Position=UDim2.new(0,10,1,-36)
    closeBtn.BackgroundColor3=C.GREEN_DARK; closeBtn.Text="[ FERMER ]"
    closeBtn.TextColor3=C.GREEN; closeBtn.TextSize=10; closeBtn.Font=Enum.Font.Code
    closeBtn.ZIndex=172; closeBtn.Parent=pop; corner(closeBtn,4)

    local function close() ov:Destroy(); pop:Destroy() end
    closeBtn.MouseButton1Click:Connect(close)
    ov.InputBegan:Connect(function(inp)
        if inp.UserInputType==Enum.UserInputType.MouseButton1
        or inp.UserInputType==Enum.UserInputType.Touch then close() end
    end)
end

mkMenuBtn(90,  "▶  JOUER",           openGame)
mkMenuBtn(144, "💬  DISCORD / AIDE", showDiscord)

-- ══════════════════════════════════════
--  ESP
-- ══════════════════════════════════════
local highlights={}

local function getHL(p)
    if highlights[p] then return highlights[p] end
    local char=p.Character; if not char then return nil end
    local h=nil
    pcall(function()
        h=Instance.new("Highlight")
        h.FillTransparency=0.85; h.OutlineTransparency=0
        h.OutlineColor=isEnemy(p) and CONFIG.ESP_COLOR_ENEMY or CONFIG.ESP_COLOR_TEAM
        h.FillColor   =isEnemy(p) and CONFIG.ESP_COLOR_ENEMY or CONFIG.ESP_COLOR_TEAM
        h.Adornee=char; h.Parent=char
    end)
    highlights[p]=h; return h
end

local function removeHL(p)
    if highlights[p] then
        pcall(function() highlights[p]:Destroy() end)
        highlights[p]=nil
    end
end

Players.PlayerRemoving:Connect(removeHL)

local espData={}

local function newLine()
    local f=Instance.new("Frame"); f.BackgroundColor3=C.GREEN
    f.BorderSizePixel=0; f.AnchorPoint=Vector2.new(0.5,0.5)
    f.ZIndex=5; f.Parent=ESPCanvas; return f
end

local function newLabel()
    local l=Instance.new("TextLabel"); l.BackgroundTransparency=1
    l.TextColor3=C.GREEN; l.TextSize=11; l.Font=Enum.Font.Code
    l.TextStrokeTransparency=0.2; l.TextStrokeColor3=Color3.new(0,0,0)
    l.ZIndex=6; l.Parent=ESPCanvas; return l
end

local function drawLine(line,a,b,col,thick)
    local dx,dy=b.X-a.X,b.Y-a.Y; local len=math.sqrt(dx*dx+dy*dy)
    if len<1 then line.Visible=false; return end
    line.Size=UDim2.new(0,len,0,thick)
    line.Position=UDim2.new(0,(a.X+b.X)/2,0,(a.Y+b.Y)/2)
    line.Rotation=math.deg(math.atan2(dy,dx))
    line.BackgroundColor3=col; line.Visible=true
end

local function drawCornerBox(d, topLeft, botRight, col)
    -- 4 coins style "corner brackets" autour du joueur
    local corners = d.corners
    local cw = math.max(6, (botRight.X-topLeft.X)*0.18)
    local ch = math.max(6, (botRight.Y-topLeft.Y)*0.18)
    local thick = 2

    -- TopLeft
    corners[1].Size=UDim2.new(0,cw,0,thick); corners[1].Position=UDim2.new(0,topLeft.X,0,topLeft.Y)
    corners[2].Size=UDim2.new(0,thick,0,ch);  corners[2].Position=UDim2.new(0,topLeft.X,0,topLeft.Y)
    -- TopRight
    corners[3].Size=UDim2.new(0,cw,0,thick); corners[3].Position=UDim2.new(0,botRight.X-cw,0,topLeft.Y)
    corners[4].Size=UDim2.new(0,thick,0,ch);  corners[4].Position=UDim2.new(0,botRight.X-thick,0,topLeft.Y)
    -- BotLeft
    corners[5].Size=UDim2.new(0,cw,0,thick); corners[5].Position=UDim2.new(0,topLeft.X,0,botRight.Y-thick)
    corners[6].Size=UDim2.new(0,thick,0,ch);  corners[6].Position=UDim2.new(0,topLeft.X,0,botRight.Y-ch)
    -- BotRight
    corners[7].Size=UDim2.new(0,cw,0,thick); corners[7].Position=UDim2.new(0,botRight.X-cw,0,botRight.Y-thick)
    corners[8].Size=UDim2.new(0,thick,0,ch);  corners[8].Position=UDim2.new(0,botRight.X-thick,0,botRight.Y-ch)

    for _,c in ipairs(corners) do
        c.BackgroundColor3=col; c.Visible=true
    end
end
local function cleanESP(p)
    if not espData[p] then return end
    for _,l  in ipairs(espData[p].lines)   do l:Destroy() end
    for _,c  in ipairs(espData[p].corners) do c:Destroy() end
    for _,lb in pairs(espData[p].labels)   do lb:Destroy() end
    if espData[p].hpbg   then espData[p].hpbg:Destroy()   end
    if espData[p].hpfill then espData[p].hpfill:Destroy()  end
    espData[p]=nil; removeHL(p)
end

local function initESP(p)
    if espData[p] then return end
    local lines={}
    for i=1,#SKELETON do lines[i]=newLine() end
    local corners={}
    for i=1,8 do
        local f=Instance.new("Frame"); f.BackgroundColor3=C.GREEN
        f.BorderSizePixel=0; f.ZIndex=6; f.Parent=ESPCanvas
        table.insert(corners,f)
    end
    local hpbg=Instance.new("Frame"); hpbg.BackgroundColor3=Color3.fromRGB(15,15,15)
    hpbg.BorderSizePixel=0; hpbg.ZIndex=6; hpbg.Parent=ESPCanvas
    local hpfill=Instance.new("Frame"); hpfill.BackgroundColor3=C.GREEN
    hpfill.BorderSizePixel=0; hpfill.ZIndex=7; hpfill.Parent=ESPCanvas
    espData[p]={
        lines=lines, corners=corners, hpbg=hpbg, hpfill=hpfill,
        labels={name=newLabel(), dist=newLabel()}
    }
end

Players.PlayerRemoving:Connect(cleanESP)

-- ══════════════════════════════════════
--  AIMBOT
-- ══════════════════════════════════════
local function getBest()
    local center=Vector2.new(Camera.ViewportSize.X/2,Camera.ViewportSize.Y/2)
    local bestD,best=CONFIG.AIM_FOV,nil
    for _,p in ipairs(Players:GetPlayers()) do
        if p==LP then continue end
        if not isEnemy(p) then continue end
        local char=p.Character; if not char then continue end
        local part=findPart(char,CONFIG.AIM_TARGET); if not part then continue end
        local hum=char:FindFirstChildOfClass("Humanoid")
        if not hum or hum.Health<=0 then continue end
        local sp,on=w2s(part:GetRenderCFrame().Position); if not on then continue end
        local d=(sp-center).Magnitude
        if d<bestD then bestD=d; best=part end
    end
    return best
end

-- ══════════════════════════════════════
--  SILENT AIM
-- ══════════════════════════════════════
local silentTarget=nil
local shootCD=0

UserInputService.InputBegan:Connect(function(inp,gp)
    if gp then return end
    -- Silent aim : PC = clic gauche, Mobile = aim button déjà tenu
    local triggerSilent = false
    if not IS_MOBILE and inp.UserInputType==Enum.UserInputType.MouseButton1 then
        triggerSilent = true
    end
    if IS_CONTROLLER and inp.KeyCode==Enum.KeyCode.ButtonR2 then
        triggerSilent = true
    end
    if triggerSilent and CONFIG.SILENT_ENABLED and silentTarget and tick()-shootCD>0.3 then
        local saved=Camera.CFrame
        local pos=silentTarget:GetRenderCFrame().Position
        Camera.CFrame=CFrame.new(saved.Position,pos)
        pcall(function()
            VIM:SendMouseButtonEvent(0,0,0,true,game,1)
            VIM:SendMouseButtonEvent(0,0,0,false,game,1)
        end)
        Camera.CFrame=saved
        shootCD=tick()
    end
end)

-- ══════════════════════════════════════
--  AUTO-SHOOT
-- ══════════════════════════════════════
local lastShot=0
local SHOOT_CD=0.5
local confirmTarget=nil
local confirmStart=0

local ConfirmBg=Instance.new("Frame")
ConfirmBg.Size=UDim2.new(0,120,0,3)
ConfirmBg.AnchorPoint=Vector2.new(0.5,0.5)
ConfirmBg.Position=UDim2.new(0.5,0,0.5,18)
ConfirmBg.BackgroundColor3=Color3.fromRGB(20,40,20)
ConfirmBg.ZIndex=14; ConfirmBg.Visible=false; ConfirmBg.Parent=SG
corner(ConfirmBg,999)

local ConfirmFill=Instance.new("Frame")
ConfirmFill.Size=UDim2.new(0,0,1,0)
ConfirmFill.BackgroundColor3=C.GREEN
ConfirmFill.ZIndex=15; ConfirmFill.Parent=ConfirmBg; corner(ConfirmFill,999)

local function isVisible(part)
    local origin=Camera.CFrame.Position
    local target=part:GetRenderCFrame().Position
    local params=RaycastParams.new()
    params.FilterType=Enum.RaycastFilterType.Exclude
    local ex={}
    if LP.Character then table.insert(ex,LP.Character) end
    for _,p in ipairs(Players:GetPlayers()) do
        if p.Character and not isEnemy(p) then table.insert(ex,p.Character) end
    end
    params.FilterDescendantsInstances=ex
    local r=workspace:Raycast(origin,target-origin,params)
    if not r then return true end
    return r.Instance:IsDescendantOf(part.Parent)
end

local shooting=false
local function doShoot()
    if shooting then return end; shooting=true
    pcall(function()
        VIM:SendMouseButtonEvent(0,0,0,true,game,1)
        VIM:SendMouseButtonEvent(0,0,0,false,game,1)
    end)
    pcall(function()
        local tool=LP.Character and LP.Character:FindFirstChildOfClass("Tool")
        if tool then
            for _,c in ipairs(tool:GetChildren()) do
                if c:IsA("RemoteEvent") then c:FireServer(Camera.CFrame.LookVector) end
            end
        end
    end)
    task.wait(0.05); shooting=false
end

local function tryShoot()
    if not CONFIG.AUTO_SHOOT then
        confirmTarget=nil; ConfirmBg.Visible=false; return
    end
    if tick()-lastShot<SHOOT_CD then return end
    local center=Vector2.new(Camera.ViewportSize.X/2,Camera.ViewportSize.Y/2)
    local found=nil
    for _,p in ipairs(Players:GetPlayers()) do
        if p==LP then continue end
        if not isEnemy(p) then continue end
        local char=p.Character; if not char then continue end
        local hum=char:FindFirstChildOfClass("Humanoid")
        if not hum or hum.Health<=0 then continue end
        local part=findPart(char,CONFIG.AUTO_PART); if not part then continue end
        local sp,on,depth=w2s(part:GetRenderCFrame().Position)
        if not on or depth<=0 then continue end
        if (sp-center).Magnitude>CONFIG.AIM_FOV then continue end
        if not isVisible(part) then continue end
        found=p; break
    end
    if found then
        if confirmTarget~=found then confirmTarget=found; confirmStart=tick() end
        local elapsed=tick()-confirmStart
        local prog=math.min(elapsed/CONFIG.CONFIRM_TIME,1)
        ConfirmBg.Visible=true
        ConfirmFill.Size=UDim2.new(0,math.floor(120*prog),1,0)
        ConfirmFill.BackgroundColor3=Color3.fromRGB(
            math.floor(255*(1-prog)),math.floor(200+55*prog),50)
        if elapsed>=CONFIG.CONFIRM_TIME then
            task.spawn(doShoot); lastShot=tick(); confirmTarget=nil
            ConfirmFill.Size=UDim2.new(0,0,1,0)
        end
    else
        confirmTarget=nil; confirmStart=0; ConfirmBg.Visible=false
    end
end

-- ══════════════════════════════════════
--  BOUCLE
-- ══════════════════════════════════════

-- Aimbot via BindToRenderStep PRIORITÉ 201 (après Camera = 200)
-- Cela garantit que notre Camera.CFrame écrase celui du jeu
RunService:BindToRenderStep("AimbotStep", 201, function()
    FOVFrame.Visible = CONFIG.SHOW_FOV

    -- Détection aim selon device
    local aiming = false
    if IS_MOBILE or IS_CONTROLLER then
        aiming = aimActive
    else
        aiming = UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)
    end

    if CONFIG.AIM_ENABLED and aiming then
        local best = getBest()
        if best then
            local ok, pos = pcall(function()
                return best:GetRenderCFrame().Position
            end)
            if ok and pos then
                local _, on = w2s(pos)
                if on then
                    local cf = Camera.CFrame
                    local t  = math.min(1, 1 / CONFIG.AIM_SMOOTH)
                    Camera.CFrame = cf:Lerp(CFrame.new(cf.Position, pos), t)
                end
            end
        end
    end

    if CONFIG.SILENT_ENABLED then
        silentTarget = getBest()
    else
        silentTarget = nil
    end
end)

RunService.RenderStepped:Connect(function()
    tryShoot()

    -- ESP
    for _,p in ipairs(Players:GetPlayers()) do
        if p==LP then continue end
        local char=p.Character
        local hum=char and char:FindFirstChildOfClass("Humanoid")
        local dist=getDist(p)
        local alive=char and hum and hum.Health>0

        -- 3D Highlight
        if CONFIG.ESP_3D and alive then
            local h=getHL(p)
            if h then
                h.OutlineColor=isEnemy(p) and CONFIG.ESP_COLOR_ENEMY or CONFIG.ESP_COLOR_TEAM
                h.FillColor   =isEnemy(p) and CONFIG.ESP_COLOR_ENEMY or CONFIG.ESP_COLOR_TEAM
                h.Adornee=char
            end
        else
            removeHL(p)
        end

        -- Skeleton + box + labels
        local show=alive and dist<=CONFIG.ESP_MAX_DIST and CONFIG.ESP_SKELETON
        if not show then
            if espData[p] then
                for _,l in ipairs(espData[p].lines)   do l.Visible=false end
                for _,c in ipairs(espData[p].corners) do c.Visible=false end
                for _,lb in pairs(espData[p].labels)  do lb.Visible=false end
                if espData[p].hpbg   then espData[p].hpbg.Visible=false   end
                if espData[p].hpfill then espData[p].hpfill.Visible=false  end
            end
            continue
        end

        initESP(p)
        local col = isEnemy(p) and CONFIG.ESP_COLOR_ENEMY or CONFIG.ESP_COLOR_TEAM
        local d   = espData[p]

        -- Squelette
        for i,bone in ipairs(SKELETON) do
            local p1=char:FindFirstChild(bone[1])
            local p2=char:FindFirstChild(bone[2])
            if p1 and p2 then
                local s1,o1=w2s(p1:GetRenderCFrame().Position)
                local s2,o2=w2s(p2:GetRenderCFrame().Position)
                if o1 and o2 then drawLine(d.lines[i],s1,s2,col,1.5)
                else d.lines[i].Visible=false end
            else d.lines[i].Visible=false end
        end

        -- Boîte coin + HP bar calculées depuis Head + HRP + Feet
        local head  = char:FindFirstChild("Head")
        local root  = char:FindFirstChild("HumanoidRootPart")
        local foot  = char:FindFirstChild("LeftFoot") or char:FindFirstChild("Left Leg")
        if head and root then
            local hs, hon = w2s(head:GetRenderCFrame().Position)
            local rs, ron = w2s(root:GetRenderCFrame().Position)
            local fs, fon
            if foot then fs,fon=w2s(foot:GetRenderCFrame().Position)
            else fs=Vector2.new(rs.X, rs.Y+60); fon=ron end

            if hon and ron then
                -- Calcul bounding box
                local minX = math.min(hs.X, rs.X) - 22
                local maxX = math.max(hs.X, rs.X) + 22
                local minY = hs.Y - 14
                local maxY = fon and fs.Y+6 or rs.Y+60

                -- Coins
                drawCornerBox(d, Vector2.new(minX,minY), Vector2.new(maxX,maxY), col)

                -- Barre HP à gauche de la boîte (verticale)
                local barH = maxY - minY
                local hpRatio = hum.Health / hum.MaxHealth
                local hpColor = Color3.fromRGB(
                    math.floor(255*(1-hpRatio)),
                    math.floor(220*hpRatio), 30)
                d.hpbg.Size     = UDim2.new(0,3,0,barH)
                d.hpbg.Position = UDim2.new(0,minX-6,0,minY)
                d.hpbg.Visible  = CONFIG.ESP_SHOW_HP

                d.hpfill.Size     = UDim2.new(0,3,0,math.floor(barH*hpRatio))
                d.hpfill.Position = UDim2.new(0,minX-6,0,minY + barH*(1-hpRatio))
                d.hpfill.BackgroundColor3 = hpColor
                d.hpfill.Visible = CONFIG.ESP_SHOW_HP

                -- Nom au-dessus
                d.labels.name.Size     = UDim2.new(0,140,0,15)
                d.labels.name.Position = UDim2.new(0,(minX+maxX)/2-70,0,minY-17)
                d.labels.name.Text     = p.Name
                d.labels.name.TextColor3 = col
                d.labels.name.TextSize = 11
                d.labels.name.Font     = Enum.Font.GothamBold
                d.labels.name.Visible  = CONFIG.ESP_SHOW_NAME

                -- Distance en dessous
                d.labels.dist.Size     = UDim2.new(0,100,0,12)
                d.labels.dist.Position = UDim2.new(0,(minX+maxX)/2-50,0,maxY+3)
                d.labels.dist.Text     = math.floor(dist).."m"
                d.labels.dist.TextColor3 = Color3.fromRGB(150,220,150)
                d.labels.dist.TextSize = 10
                d.labels.dist.Font     = Enum.Font.Code
                d.labels.dist.Visible  = CONFIG.ESP_SHOW_DIST
            else
                for _,c  in ipairs(d.corners) do c.Visible=false end
                for _,lb in pairs(d.labels)   do lb.Visible=false end
                d.hpbg.Visible=false; d.hpfill.Visible=false
            end
        end
    end
end)

-- ══════════════════════════════════════
--  LANCEMENT
-- ══════════════════════════════════════
task.spawn(function()
    runIntro(function()
        MenuBG.Visible=true; MenuBG.BackgroundTransparency=1
        MenuCard.Position=UDim2.new(0.5,0,0.65,0); MenuCard.BackgroundTransparency=1
        tw(MenuBG,{BackgroundTransparency=0.15},0.35)
        tw(MenuCard,{Position=UDim2.new(0.5,0,0.5,0),BackgroundTransparency=0},0.42,Enum.EasingStyle.Back)
    end)
end)

print("[ COMBAT CORE V4 ]  Ctrl = Panel  |  Clic droit = Aimbot")
