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

```
