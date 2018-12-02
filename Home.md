Функция считывает строку.
``` haxe
char* EnterString()
{
	int size = 0;
	printf("Введите строку: ");
	char* resultStr = new char[1];
	resultStr[0] = '\0';
	int ch = 0;
	while (ch != '\n')
	{
		ch = getchar();
		printf("%c", ch);
		size = strlen(resultStr);
		char* string = new char[size + 2];
		strcpy(string, resultStr);
		string[size] = ch;
		string[size + 1] = '\0';
		delete[] resultStr;
		resultStr = string;
		if ((ch == 8) && size >= 0)
		{
			system("cls");
			resultStr[size] = '\0';
			printf("%s", resultStr);
			size--;
		}
	}
	return resultStr;
}
