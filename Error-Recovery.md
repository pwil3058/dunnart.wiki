Although it is not generally recommended (due to the difficulty of predicting outcomes), there is provision for attempting error recovery in the event of syntax error.

MORE TO COME LATER

    class DDSyntaxErrorData {
        DDToken unexpectedToken;
        string matchedText;
        DDCharLocation location;
        DDToken[] expectedTokens;
        uint skipCount;

        override string toString() { ... }

        string expected_tokens_as_string() { ... }
    }
