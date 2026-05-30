idf_component_register(SRCS "main.c"
                            "board_audio.c"
                            "speech_recognition.c"
                            "display_ui.c"
                            "round_display.c"
                    INCLUDE_DIRS "."
                    REQUIRES esp-sr driver esp_timer freertos esp_lcd esp_lcd_gc9a01 esp_lvgl_port lvgl)
