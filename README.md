        #include <stdio.h>
        #include <time.h>
        #include <windows.h>
        #include <conio.h>
        
        #define SPACE_DIGIT 10
        
        char *digits[11][5] = {
            {" ### ", "#   #", "#   #", "#   #", " ### "}, // 0
            {"  #  ", " ##  ", "  #  ", "  #  ", " ### "}, // 1
            {" ### ", "#   #", "   # ", "  #  ", "#####"}, // 2
            {" ### ", "    #", " ### ", "    #", " ### "}, // 3
            {"#   #", "#   #", "#####", "    #", "    #"}, // 4
            {"#####", "#    ", "#### ", "    #", "#### "}, // 5
            {" ### ", "#    ", "#### ", "#   #", " ### "}, // 6
            {"#####", "    #", "   # ", "  #  ", "  #  "}, // 7
            {" ### ", "#   #", " ### ", "#   #", " ### "}, // 8
            {" ### ", "#   #", " ####", "    #", " ### "}, // 9
            {"     ", "     ", "     ", "     ", "     "}  // SPACE
        };
        
        char *colon[5] = {
            "     ",
            "  #  ",
            "     ",
            "  #  ",
            "     "
        };
        
        void print_big_digit(int d, int line) {
            printf("%s ", digits[d][line]);
        }
        
        void print_colon(int line) {
            printf("%s ", colon[line]);
        }
        
        void print_blank(int line, int count) {
            for (int i = 0; i < count; i++)
                printf("      ");
        }
        
        void gotoxy(int x, int y) {
            COORD pos = {x, y};
            SetConsoleCursorPosition(GetStdHandle(STD_OUTPUT_HANDLE), pos);
        }
        
        int main() {
            int mode24 = 1;
            int show_seconds = 1;
            int running = 1;
            const int console_width = 80;
        
            system("cls");
        
            while (running) {
                if (_kbhit()) {
                    int ch = _getch();
                    if (ch == 'q' || ch == 'Q') running = 0;
                    else if (ch == 'm' || ch == 'M') mode24 = !mode24;
                    else if (ch == 's' || ch == 'S') show_seconds = !show_seconds;
                }
        
                time_t t = time(NULL);
                struct tm tm = *localtime(&t);
        
                int hour = tm.tm_hour;
                int is_pm = 0;
                if (!mode24) {
                    is_pm = (hour >= 12);
                    hour = hour % 12;
                    if (hour == 0) hour = 12;
                }
        
                int h1 = hour / 10;
                int h2 = hour % 10;
                if (!mode24 && h1 == 0) h1 = SPACE_DIGIT;
        
                int m1 = tm.tm_min / 10;
                int m2 = tm.tm_min % 10;
                int s1 = tm.tm_sec / 10;
                int s2 = tm.tm_sec % 10;
        
                int digit_width = 6;
                int colon_width = 6;
        
                int total_width = digit_width * 2 + colon_width + digit_width * 2;
                if (show_seconds) total_width += colon_width + digit_width * 2;
        
                int left_padding = (console_width - total_width) / 2;
                if (left_padding < 0) left_padding = 0;
        
                gotoxy(0, 0);
                printf("단축키: M - 12시 / 24시 | S - 초 단위 표시 | Q - 나가기\n\n");
        
                for (int i = 0; i < 5; i++) {
                    for (int sp = 0; sp < left_padding; sp++) printf(" ");
                    print_big_digit(h1, i);
                    print_big_digit(h2, i);
                    print_colon(i);
                    print_big_digit(m1, i);
                    print_big_digit(m2, i);
                    if (show_seconds) {
                        print_colon(i);
                        print_big_digit(s1, i);
                        print_big_digit(s2, i);
                    } else {
                        print_blank(i, 3);
                    }
                    printf("\n");
                }
        
                char datebuf[64];
                snprintf(datebuf, sizeof(datebuf), "%04d-%02d-%02d",
                         tm.tm_year + 1900, tm.tm_mon + 1, tm.tm_mday);
                if (!mode24) printf("\n%*s %s\n", (console_width / 2), datebuf, is_pm ? "PM" : "AM");
                else printf("\n%*s\n", (console_width / 2), datebuf);
        
                Sleep(500);
            }
            return 0;
        }
