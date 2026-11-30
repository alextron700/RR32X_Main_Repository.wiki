```cpp

stringResult validateString(const std::vector<Token>& tokens, uint64_t lineNo = 0) {
	if (tokens.empty()) {
		std::cerr << "Error: No tokens to validate." << std::endl;
		std::cerr << "On line " << lineNo + 1 << std::endl;
		return INVALID_STRING;
	}
	int balance = 0;
	bool foundStart = false;
	for (const auto& token : tokens) {
		if (token.type == STRING_START || token.type == PACKED_STRING_START) {
			balance++;
			foundStart = true;
		}
		if (((token.type == STRING || token.type == PACKED_STRING) && balance > 0) || balance > 1) {
			std::cerr << "Error: Strings may not contain Strings. If you intended to have quotes in your String, mark them like you would in C++." << std::endl;
			std::cerr << "On line " << lineNo + 1 << std::endl;
			return INVALID_STRING;
		}
		else if (token.type == STRING_END) {
			balance--;
		}
		if (balance < 0) {
			std::cerr << "Error: Mismatched string tokens." << std::endl;
			std::cerr << "On line " << lineNo + 1 << std::endl;
			return INVALID_STRING;
		}
	}
	if (balance != 0) {
		std::cerr << "Error: Mismatched string tokens." << std::endl;
		std::cerr << "On line " << lineNo + 1 << std::endl;
		return INVALID_STRING;
	}
	if (!foundStart)
	{
		return STRING_NOT_FOUND;
	}
	return VALID_STRING;
}

int validateMemoryExpression(const Instruction* instruction, const std::vector<Token>& tokens, int startingPoint, uint64_t lineNo = 0)
{
	int scanPoint = startingPoint + 1;
	int idxCount = 0;
	if (instruction->encoding == 0x18 || instruction->encoding == 0x19)
	{
		const std::vector<tokenType> BBTokens = { BOUNCEBACK_MODE,OPEN_ROUND_BRACKET,REGISTER,CLOSE_ROUND_BRACKET,COLON };
		if (tokens.size() - scanPoint >= BBTokens.size())
		{
			for (int i = 0; i < BBTokens.size(); i++)
			{
				if (tokens[scanPoint + i].type == BBTokens[i])
				{
					idxCount++;
				}
			}
		}
		scanPoint += idxCount;
		if (idxCount != 0 && idxCount != BBTokens.size())
		{
			std::cerr << "Error: Incomplete Bounceback token sequence found. Missing a "<< token_names.at(BBTokens[idxCount]) << std::endl;
			std::cerr << "On line " << lineNo + 1 << std::endl;
			return -1;
		}
		if (tokens[scanPoint].type == OPEN_ROUND_BRACKET)
		{
			scanPoint++;
		}
		std::vector<std::vector<tokenType>> MemoryModesWidths = {
			{REGISTER,CLOSE_ROUND_BRACKET,WIDTH_SPECIFIER},    
			{REGISTER, PLUS, REGISTER,CLOSE_ROUND_BRACKET,WIDTH_SPECIFIER}, 
			{IMMEDIATE_HEX,CLOSE_ROUND_BRACKET,WIDTH_SPECIFIER}, 
			{LABEL_REFERENCE,CLOSE_ROUND_BRACKET,WIDTH_SPECIFIER}, 
			{PC, PLUS, REGISTER,CLOSE_ROUND_BRACKET,WIDTH_SPECIFIER}, 
			{OPEN_SQUARE_BRACKET, REGISTER, PLUS, REGISTER, CLOSE_SQUARE_BRACKET,CLOSE_ROUND_BRACKET,WIDTH_SPECIFIER}, 
			{REGISTER,CLOSE_ROUND_BRACKET},
			{REGISTER, PLUS, REGISTER,CLOSE_ROUND_BRACKET},
			{IMMEDIATE_HEX,CLOSE_ROUND_BRACKET},
			{LABEL_REFERENCE,CLOSE_ROUND_BRACKET},
			{PC, PLUS, REGISTER,CLOSE_ROUND_BRACKET},
			{OPEN_SQUARE_BRACKET, REGISTER, PLUS, REGISTER, CLOSE_SQUARE_BRACKET,CLOSE_ROUND_BRACKET},
			{REGISTER},
			{REGISTER, PLUS, REGISTER},
			{IMMEDIATE_HEX},
			{LABEL_REFERENCE},
			{PC, PLUS, REGISTER},
			{OPEN_SQUARE_BRACKET, REGISTER, PLUS, REGISTER, CLOSE_SQUARE_BRACKET}
		};
		int matchCounter = 0;
		for (int i = 0; i < MemoryModesWidths.size(); i++)
		{
			if (MemoryModesWidths[i].size() > tokens.size() - scanPoint)
			{
				continue;
			}
			for (int j = 0; j < MemoryModesWidths[i].size(); j++)
			{
				
				if (tokens[scanPoint + j].type == MemoryModesWidths[i][j])
				{
					matchCounter++;
					if (matchCounter == MemoryModesWidths[i].size())
					{
						if (MemoryModesWidths[i][j] == WIDTH_SPECIFIER)
						{
							if (MemoryModesWidths[i][0] != PC && tokens[scanPoint + j].value == "(H16)")
							{
								std::cerr << "Error: This address mode does not support the (H16) access specifier." << std::endl;
								std::cerr << "On line " << lineNo + 1 << std::endl;
								return -1;
							}
						}
						scanPoint += matchCounter;
						if (tokens[scanPoint].type == CLOSE_SQUARE_BRACKET)
						{
							return scanPoint;
						}
						scanPoint-= matchCounter;
						break;
					}
				}
				else {
					matchCounter = 0;
					continue;
				}
			}
		}

		std::vector<std::vector<tokenType>> ExtraModes = {
		{REGISTER, PLUS, IMMEDIATE_HEX,CLOSE_ROUND_BRACKET},
		{REGISTER, PLUS, IMMEDIATE_DEC,CLOSE_ROUND_BRACKET},
		{REGISTER, PLUS, LABEL_REFERENCE,CLOSE_ROUND_BRACKET},
		{OPEN_SQUARE_BRACKET,REGISTER,CLOSE_SQUARE_BRACKET,PLUS,REGISTER,CLOSE_ROUND_BRACKET},
		{REGISTER,PLUS,EQUALS,REGISTER,CLOSE_ROUND_BRACKET},
		{REGISTER, PLUS, IMMEDIATE_HEX},
		{REGISTER, PLUS, IMMEDIATE_DEC},
		{REGISTER, PLUS, LABEL_REFERENCE},
		{OPEN_SQUARE_BRACKET,REGISTER,CLOSE_SQUARE_BRACKET,PLUS,REGISTER},
		{REGISTER,PLUS,EQUALS,REGISTER},
		};
		int matchCounter2 = 0;
		for (int i = 0; i < ExtraModes.size(); i++)
		{
			for (int j = 0; j < ExtraModes[i].size(); j++)
			{
				if (tokens[scanPoint + j].type == ExtraModes[i][j])
				{
					matchCounter2++;
					if (matchCounter2 == ExtraModes[i].size())
					{
						scanPoint += matchCounter2;
						if (tokens[scanPoint].type == CLOSE_SQUARE_BRACKET)
						{
							return scanPoint;
						}
						else {
							std::cerr << "Error: Incomplete memory expression. Memory Expressions need a closing square bracket." << std::endl;
							std::cerr << "On line " << lineNo + 1 << std::endl;
							return -1;
						}
					}

				}
				else if (tokens[scanPoint + j].type == WIDTH_SPECIFIER)
				{
					std::cerr << "Error: This address mode does not support width specifiers." << std::endl;
					std::cerr << "On line " << lineNo + 1 << std::endl;
					return -1;
				}
				else {
					matchCounter2 = 0;
					continue;
				}
			}
		}
		std::cerr << "Error: Address mode is not supported." << std::endl;
		std::cerr << "On line " << lineNo + 1 << std::endl;
		return -1;
	}
	if (instruction->encoding == 0x1A || instruction->encoding == 0x1F)
	{
		const std::vector<std::vector<tokenType>> BranchFormats = {
			{REGISTER},
			{IMMEDIATE_HEX},
			{LABEL_REFERENCE},
			{PC, PLUS, IMMEDIATE_HEX},
			{PC, PLUS, IMMEDIATE_DEC},
			{PC, MINUS, IMMEDIATE_HEX},
			{PC, MINUS, IMMEDIATE_DEC},
			{REGISTER,PLUS,REGISTER},
			{IMMEDIATE_HEX, PLUS, REGISTER},
			{LABEL_REFERENCE, PLUS, REGISTER},
			{OPEN_SQUARE_BRACKET, REGISTER, PLUS, REGISTER, CLOSE_SQUARE_BRACKET},
			{OPEN_SQUARE_BRACKET, IMMEDIATE_HEX, PLUS, REGISTER, CLOSE_SQUARE_BRACKET},
			{OPEN_SQUARE_BRACKET, LABEL_REFERENCE, PLUS, REGISTER, CLOSE_SQUARE_BRACKET},
			{OPEN_SQUARE_BRACKET, PC, PLUS, REGISTER, CLOSE_SQUARE_BRACKET},
			{OPEN_SQUARE_BRACKET, PC, PLUS, IMMEDIATE_HEX, PLUS, REGISTER,CLOSE_SQUARE_BRACKET},
			{OPEN_SQUARE_BRACKET, PC, PLUS, IMMEDIATE_DEC,PLUS, REGISTER,CLOSE_SQUARE_BRACKET },
			{OPEN_SQUARE_BRACKET,REGISTER,CLOSE_SQUARE_BRACKET,PLUS,REGISTER},
			{OPEN_SQUARE_BRACKET,IMMEDIATE_HEX,CLOSE_SQUARE_BRACKET,PLUS,REGISTER},
			{OPEN_SQUARE_BRACKET,LABEL_REFERENCE,CLOSE_SQUARE_BRACKET,PLUS,REGISTER },
			{OPEN_SQUARE_BRACKET, PC, CLOSE_SQUARE_BRACKET, PLUS, REGISTER},
			{OPEN_SQUARE_BRACKET, PC, PLUS, IMMEDIATE_HEX,CLOSE_SQUARE_BRACKET, PLUS, REGISTER},
			{OPEN_SQUARE_BRACKET, PC, PLUS, IMMEDIATE_DEC,CLOSE_SQUARE_BRACKET, PLUS, REGISTER},
		};
		bool sawPC = false;;
		try {
			for (int i = 0; i < BranchFormats.size(); i++)
			{
				int matchCounter = 0;
				for (int j = 0; j < BranchFormats[i].size(); j++)
				{
					if (tokens.at(scanPoint + j).type == BranchFormats[i][j])
					{
						matchCounter++;
						if (BranchFormats[i][j] == PC)
						{
							sawPC = true;
						}
						if (sawPC && (BranchFormats[i][j] == IMMEDIATE_HEX || BranchFormats[i][j]== IMMEDIATE_DEC))
						{
							int output = turnIntoBitpattern(tokens.at(scanPoint + j));
							if (output > 32767 || output < -32768)
							{
								std::cerr << "Error: Short pointers can only fit a signed int16 range! (+32,767 to -32,768)" << std::endl;
								std::cerr << "On line " << lineNo + 1 << std::endl;
								return -1;
							}
						}
						if (matchCounter == BranchFormats[i].size())
						{
							scanPoint += matchCounter;
							return scanPoint;
						}
					}
					else {
						matchCounter = 0;
						continue;
					}
				}
			}
		}
		catch (const std::out_of_range& e)
		{
			return 0;
		}
		std::cerr << "Error: Branch / Call mode is not supported." << std::endl;
		std::cerr << "On line " << lineNo + 1 << std::endl;
		return -1;
	}
	if (instruction->encoding == 0x35 || instruction->encoding == 0x36 || instruction->encoding == 0x37 || instruction->encoding == 0x3D)
	{
		const std::vector<std::vector<tokenType>> SimpleFormats = {
			{REGISTER},
			{IMMEDIATE_HEX},
			{LABEL_REFERENCE},
			{OPEN_ROUND_BRACKET,REGISTER,CLOSE_ROUND_BRACKET,WIDTH_SPECIFIER},
			{OPEN_ROUND_BRACKET,REGISTER,CLOSE_ROUND_BRACKET },
		};
		for (int i = 0; i < SimpleFormats.size(); i++)
		{
			int matchCounter = 0;
			for (int j = 0; j < SimpleFormats[i].size(); j++)
			{
				if (tokens[scanPoint + j].type == SimpleFormats[i][j])
				{
					matchCounter++;
					if (matchCounter == SimpleFormats[i].size())
					{
						if (SimpleFormats[i][j] == WIDTH_SPECIFIER)
						{
							if (tokens[scanPoint + j].value == "(H16)")
							{
								std::cerr << "Error: This address mode does not support the (H16) access specifier.\n Should you need it, use an LDM or STM instruction. (Those have the PC-relative address mode which supports (H16))." << std::endl;
								std::cerr << "On line " << lineNo + 1 << std::endl;
								return -1;
							}
						}
						scanPoint += matchCounter;
						return scanPoint;
					}
				}
				else {
					matchCounter = 0;
					continue;
				}
			}
		}
		std::cerr << "Error: Simple Memory Operands (Those outside STM,LDM,CAL,STJ), do not support this address mode." << std::endl;
		std::cerr << "On line " << lineNo + 1 << std::endl;
		return -1;
	}

	return 0;
}

void handleBranch(std::vector<Token>& line, std::vector<unsigned char>& result, tokenType Type, int i, bool isSTJ, std::string Value)
{
	static int shortPointerCounter = 0;
	static bool foundPC = false;
	static bool foundImm = false;
	static bool foundMemory = false;
	static bool foundIndirection = false;
	static bool isLabelReference = false;
	static bool isShortPointer = false;
	static int indexOfClosingBracket = 0;
	static int indexOfImm = 0;
	static int indexOfPlus = 0;
	static std::vector<int> registerIndices = {};
	static int mode = 0;
	// we don't bother validating this ourselves because validateMemoryExpression() does it for us. 
	if (Type == PC)
	{
		shortPointerCounter++;
		foundPC = true;
	}
	if (Type == PLUS)
	{
		shortPointerCounter++;
		indexOfPlus = i;
	}
	if (Type == MEMORY_ADDRESS)
	{
		foundMemory = true;
	}
	if (Type == OPEN_SQUARE_BRACKET)
	{
		foundIndirection = true;
	}
	if (Type == CLOSE_SQUARE_BRACKET && i < line.size() - 1)
	{
		indexOfClosingBracket = i;
	}
	if (Type == IMMEDIATE_DEC || Type == IMMEDIATE_HEX)
	{
		shortPointerCounter++;
		foundImm = true;
		indexOfImm = i;
	}
	if (Type == REGISTER)
	{
		registerIndices.push_back(i);
	}
	if (Type == LABEL_REFERENCE)
	{
		foundImm = true;
		indexOfImm = i;
		isLabelReference = true;
	}
	if (shortPointerCounter == 3)
	{
		mode = 0xC0; // short pointer PC + 1
		isShortPointer = true;
	}
	else if (foundPC && !foundImm)
	{
		mode = 0x80; // PC PC
	}
	else if ((foundImm && !foundPC))
	{
		mode = 0x40; // immediate 0xAAAAA
	}
	if (registerIndices.size() == 0)
	{
		registerIndices.push_back(0);
	}
	if (foundMemory)
	{
		if (!foundIndirection)
		{
			mode |= 0x10; // Pointer, Indexed: M$[X + Rii]
		}
		else if (indexOfPlus < indexOfClosingBracket)
		{
			mode |= 0x20; // Indirect Indexed: M$[[X] + Rii]
		}
		else if (indexOfPlus > indexOfClosingBracket)
		{
			mode |= 0x30; // Indexed Indirect: M$[[X + Rii]]
		}
	}
	if (registerIndices.size() > 0)
	{
		int firstRegister = turnIntoBitpattern(line[registerIndices[0]]);
		int valueToAddToBase = (firstRegister & 0x30) >> 4;
		if (isSTJ)
		{
			result.push_back(static_cast<unsigned char>(0x1A + valueToAddToBase));
		}
		else {
			result.push_back(static_cast<unsigned char>(0x1F + valueToAddToBase));
		}
		if ((mode & 0xC0) != 0xC0)
		{
			result.push_back(static_cast<unsigned char>(mode | (firstRegister & 0xF)));
			if (registerIndices.size() > 1)
			{
				result.push_back(static_cast<unsigned char>(turnIntoBitpattern(line[registerIndices[1]]) & 0x3F));
				result.push_back(static_cast<unsigned char>(0x00));
			}
			else
			{
				result.push_back(static_cast<unsigned char>(0x00));
				result.push_back(static_cast<unsigned char>(0x00));
			}
		}
		else {
			if (isShortPointer && (foundImm && !isLabelReference))
			{
				int immediate = turnIntoBitpattern(line[indexOfImm]);
				unsigned char immHi = (immediate & 0xFF00) >> 8;
				unsigned char immLo = immediate & 0xFF;
				result.push_back(immHi);
				result.push_back(immLo);
			}
			else {
				if (foundImm && !isLabelReference)
				{
					bytify(line,indexOfImm, result);

				}if (foundImm && isLabelReference)
				{
					uint32_t address = symbolTable.at(Value) & 0xFFFFFFFF;
					bytify(line, result, address);
				}
			}
		}

	}
	if (resetStatics)
	{
		 shortPointerCounter = 0;
		foundPC = false;
	    foundImm = false;
		foundMemory = false;
	    foundIndirection = false;
		 isLabelReference = false;
		 isShortPointer = false;
		 indexOfClosingBracket = 0;
		 indexOfImm = 0;
		 indexOfPlus = 0;
		 registerIndices = {};
		 mode = 0;
	}
}
// encode a memory expression
bool handleMemory(std::vector<Token>& line, std::vector<unsigned char>& result, tokenType Type, int i, bool isLDM, std::string Value)
{
	static int startingPoint = 0;
	static bool foundMemStart = false;
	static int bouncebackCounter = 0;
	static bool isBounceback = false;
	static Token DstReg = Token{};
	static Token DstWidth = Token{};
	static bool explicitWidth = false;
	static bool hasRegister = false;
	if (resetStatics)
	{
		startingPoint = 0;
		foundMemStart = false;
		bouncebackCounter = 0;
		isBounceback = false;
		DstReg = Token{};
		DstWidth = Token{};
		 explicitWidth = false;
		 hasRegister = false;
	}
	if (!foundMemStart)
	{
		if (Type == MEMORY_ADDRESS)
		{
			foundMemStart = true;
			startingPoint = i;
		}
		if (isLDM && Type == REGISTER)
		{
			DstReg = line[i];
			hasRegister = true;
		}
		if (isLDM && Type == WIDTH_SPECIFIER)
		{
			DstWidth = line[i];
			explicitWidth = true;
		}


	}
	if (!explicitWidth && hasRegister)
	{
		DstWidth = Token{ WIDTH_SPECIFIER,"(W32)" };
		explicitWidth = true;
	}
	else {
		static int bouncebackRegister = 0;
		if (Type == BOUNCEBACK_MODE || Type == OPEN_ROUND_BRACKET || Type == REGISTER || Type == CLOSE_ROUND_BRACKET ||Type == COLON)
		{
			bouncebackCounter++;
		}
		if (Type == REGISTER && bouncebackCounter == 3)
		{
			bouncebackRegister = turnIntoBitpattern(line[i]) & 0x3F;
		}
		if (bouncebackCounter == 5)
		{
			startingPoint += 5;
			isBounceback = true;
		}
		static int mode = 0;
		static int indexOfPlus = 0;
		static int indexOfSquare = 0;
		static bool hasSeenFirstRegister = false;
		static bool hasSeenSecondRegister = false;
		static bool isLabel = false;
		static int indexOfImm = 0;
		static std::vector<int> registerIndices;
		if (resetStatics)
		{
			 mode = 0;
			 indexOfPlus = 0;
			 indexOfSquare = 0;
			hasSeenFirstRegister = false;
			hasSeenSecondRegister = false;
			isLabel = false;
		    indexOfImm = 0;
			registerIndices = {};
		}
		if (i > startingPoint)
		{
			if (Type == REGISTER && !hasSeenSecondRegister && hasSeenFirstRegister)
			{
				hasSeenSecondRegister = true;
				registerIndices.push_back(i);
			}
			if (Type == REGISTER && !hasSeenFirstRegister)
			{
				registerIndices.push_back(i);
				hasSeenFirstRegister = true;
			}

			if (Type == PC)
			{
				mode = 0x8; //PC - indexed
			}
			static uint32_t encodedValue = 0;
			static bool assigned = false;
			if (Type == IMMEDIATE_HEX || Type == LABEL_REFERENCE || Type == IMMEDIATE_DEC)
			{
				if (!hasSeenFirstRegister)
				{
					mode = 0x4; // immediate
				}
				else {
					mode = 0x7;
				}
				if (Type == IMMEDIATE_HEX || Type == IMMEDIATE_DEC)
				{
					encodedValue = turnIntoBitpattern(line[i]);
					assigned = true;
				}
				indexOfImm = i;
				if (Type == LABEL_REFERENCE)
				{
					isLabel = true;
					if (defineTable.find(Value) != defineTable.end())
					{
						encodedValue = defineTable.at(Value);
					}
					if (symbolTable.find(Value) != symbolTable.end())
					{
						encodedValue = static_cast<uint32_t>(symbolTable.at(Value) & 0xFFFF'FFFF);
					}
					assigned = true;
				}
			}
			if (Type == OPEN_SQUARE_BRACKET)
			{
				mode = 0xC; // indexed indirect
			}
			if (Type == CLOSE_SQUARE_BRACKET && i < line.size() - 1)
			{
				indexOfSquare = i;
			}
			if (Type == PLUS)
			{
				indexOfSquare = i;
			}
			if (indexOfSquare < indexOfPlus && mode == 0xC)
			{
				mode = 0xF; // indirect indexed
			}
			if (Type == EQUALS)
			{
				mode = 0x3;
			}
			if (Type == WIDTH_SPECIFIER && (mode & 3) == 0)
			{
				mode |= turnIntoBitpattern(line[i]);
			}
			int RegA = 0;
			int RegB = 0;
			if (hasSeenFirstRegister)
			{
				RegA = turnIntoBitpattern(line[registerIndices[0]]) & 0x3F;
			}
			if (hasSeenSecondRegister)
			{
				RegB = turnIntoBitpattern(line[registerIndices[1]]) & 0x3F;
			}
			int modeHi = (mode & 0xC) >> 2;
			int modeLo = (mode & 0x3);
			unsigned char op = 0;
			if (i > line.size() - 2)
			{
				if (isBounceback)
				{
					if (isLDM)
					{
						op = 0x40;
					}
					else {
						op = 0x80;
					}
					op |= bouncebackRegister;
				}
				else {
					op = (isLDM) ? 0x18 : 0x19;
				}
				result.push_back(op);
				int width = turnIntoBitpattern(DstWidth);
				int reg = turnIntoBitpattern(DstReg);
				width <<= 6;
				reg |= width;

				int finalMode = 0;
				/*
				desired bitpattern:
				FEDCBA9876543210
				MMBBBBBBAAIIIIII
				*/
				finalMode |= modeHi;
				finalMode <<= 6;
				finalMode |= RegA;
				finalMode << 2;
				finalMode |= modeLo;
				finalMode << 6;
				finalMode |= RegB;
				if (!isLDM)
				{
					bytify(line, result, finalMode,true);
					result.push_back(reg);
					if (assigned)
					{
						bytify(line, result, encodedValue, false);
					}
					return false;
				}
				else {
					result.push_back(reg);
					bytify(line, result, finalMode,true);
					if (assigned)
					{
						bytify(line, result, encodedValue, false);
					}
					return false;
				}
			}
		}

	}
	return true; 
}

```
