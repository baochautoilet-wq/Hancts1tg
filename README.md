-- Lua script cho Shadowrocket (auto-ghim đầu/ngực, full đỏ khi kéo tâm)
-- Cơ chế: Điều chỉnh vị trí ngắm dựa trên tốc độ kéo phím và phát hiện va chạm hitbox

local aimbot = {
    enabled = true,
    mode = "head", -- "head" hoặc "chest"
    fov = 120, -- góc quét (độ)
    smoothness = 0.35, -- độ mượt (0.1 - 0.9, thấp = nhanh)
    red_threshold = 0.85, -- ngưỡng kéo tâm để chuyển full đỏ
    recoil_comp = 0.62, -- bù giật cho từng loại súng (ngầm định)
    target_priority = "distance" -- "distance" hoặc "angle"
}

-- Hàm lấy tọa độ màn hình của đối thủ gần nhất trong FOV
local function get_closest_enemy()
    local enemies = {}
    for _, player in ipairs(engine.get_players()) do
        if player.team ~= local_player.team and player.alive then
            local screen_pos = engine.world_to_screen(player.bone_pos["head"])
            local dist = vector.distance(local_player.pos, player.pos)
            local angle = math.abs(vector.angle(local_player.angle, player.pos))
            if angle <= aimbot.fov / 2 then
                table.insert(enemies, {player = player, dist = dist, angle = angle, screen = screen_pos})
            end
        end
    end
    if #enemies == 0 then return nil end
    table.sort(enemies, function(a, b)
        if aimbot.target_priority == "distance" then return a.dist < b.dist end
        return a.angle < b.angle
    end)
    return enemies[1]
end

-- Hàm phát hiện vùng hitbox (đầu hoặc ngực)
local function get_target_bone(enemy)
    if aimbot.mode == "head" then
        return enemy.bone_pos["head"]
    else
        return enemy.bone_pos["chest"] -- hoặc "spine" nếu chest không có
    end
end

-- Biến lưu target hiện tại
local current_target = nil

-- Vòng lặp chính (chạy mỗi frame)
function aimbot.update()
    if not aimbot.enabled then return end
    
    local target_info = get_closest_enemy()
    if target_info then
        current_target = target_info.player
        local bone_pos = get_target_bone(current_target)
        local screen_x, screen_y = engine.world_to_screen(bone_pos)
        local center_x, center_y = screen_width / 2, screen_height / 2
        
        -- Tính độ lệch so với tâm màn hình
        local dx = screen_x - center_x
        local dy = screen_y - center_y
        local distance_to_center = math.sqrt(dx*dx + dy*dy)
        
        -- Xác định mức độ "kéo tâm": tỉ lệ khoảng cách đến tâm / bán kính FOV
        local pull_ratio = math.min(distance_to_center / (aimbot.fov * 0.8), 1.0)
        
        -- FULL ĐỎ: Nếu pull_ratio vượt ngưỡng, chuyển chế độ màu (gửi lệnh overlay)
        if pull_ratio >= aimbot.red_threshold then
            engine.send_command("overlay_color 255 0 0 255") -- đỏ full
            engine.send_command("vibrate 100") -- rung nhẹ báo hiệu
        else
            engine.send_command("overlay_color 0 255 0 120") -- xanh mờ (mặc định)
        end
        
        -- Áp dụng bù giật (recoil compensation) dựa trên súng đang dùng
        local current_weapon = local_player.current_weapon
        if current_weapon and current_weapon.recoil then
            aimbot.recoil_comp = current_weapon.recoil * 0.85
        end
        local smooth_dx = dx * aimbot.smoothness * (1 + aimbot.recoil_comp * 0.2)
        local smooth_dy = dy * aimbot.smoothness * (1 + aimbot.recoil_comp * 0.2)
        
        -- Kiểm tra: nếu kéo tâm quá xa -> chuyển sang ghim ngực để giảm giật
        if pull_ratio > 0.6 and aimbot.mode == "head" then
            -- Tạm thời chuyển sang ngực để tránh lệch xa
            local chest_pos = current_target.bone_pos["chest"]
            local cx, cy = engine.world_to_screen(chest_pos)
            smooth_dx = (cx - center_x) * aimbot.smoothness * 0.9
            smooth_dy = (cy - center_y) * aimbot.smoothness * 0.9
        end
        
        -- Di chuyển chuột (đầu vào analog)
        engine.move_mouse(smooth_dx, smooth_dy)
        
        -- Nếu khoảng cách đủ gần và ghim đúng vùng -> tự động bắn (nếu đang nhấn)
        if distance_to_center < 15 and local_player.is_firing then
            engine.send_command("shoot")
        end
    else
        -- Không có target -> reset trạng thái
        current_target = nil
        engine.send_command("overlay_color 0 255 0 80")
    end
end

-- Đăng ký callback cho mỗi frame
engine.register_frame_handler(aimbot.update)

-- Cấu hình nút bật/tắt (ví dụ: phím F1)
engine.register_hotkey("F1", function()
    aimbot.enabled = not aimbot.enabled
    engine.send_command("overlay_color 255 255 0 150") -- vàng báo trạng thái
    engine.send_command("vibrate 50")
end)

-- Hàm chuyển đổi chế độ ghim (F2: đầu/ngực)
engine.register_hotkey("F2", function()
    if aimbot.mode == "head" then
        aimbot.mode = "chest"
    else
        aimbot.mode = "head"
    end
    engine.send_command("overlay_text Ghim: " .. aimbot.mode)
end)

-- Ghi chú: Full đỏ chỉ xuất hiện khi kéo tâm > ngưỡng red_threshold
-- Điều chỉnh red_threshold (0.85 = 85% FOV) để tăng/giảm độ nhạy đỏ
-- Không kéo tâm -> xanh mờ, giữ ngực. Kéo nhanh quá -> đỏ + rung