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
```
