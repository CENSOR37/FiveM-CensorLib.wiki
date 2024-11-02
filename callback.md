callback

```lua
-- bind callback
cslib.callback.register("request.remote", function(in_val)
    local src = source

    if (cslib.is_server) then
        print("request.remote", src)
    end

    return ("val %s : Hello from %s"):format(in_val, cslib.service), math.random(1, 100)
end)

CreateThread(function()
    if (cslib.is_server) then
        -- server side require player source to trigger callback
        local player_src = 1
        local msg, num = cslib.callback("request.remote", player_src, "test_val").await()
        print("request.remote", msg, num)
    else
        -- using callback, can be access by after and done
        cslib.callback("request.remote", "test_val").after(function(msg, num)
            print("request.remote", msg, num)
        end)

        local cb_handler = cslib.callback("request.remote", "test_val")
        cb_handler.done(function(msg, num)
            print("request.remote", msg, num)
        end)

        -- using await
        local msg, num = cslib.callback("request.remote", "test_val").await()
        print("request.remote", msg, num)
    end
end)

```