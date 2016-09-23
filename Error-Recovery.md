Although it is not generally recommended (due to the difficulty of predicting outcomes), there is provision for attempting error recovery in the event of syntax error.

MORE TO COME LATER

    class DDSyntaxErrorData {
        DDToken unexpected_token;
        string matched_text;
        DDCharLocation location;
        DDToken[] expected_tokens;
        uint skipped_count;

        override string toString() { ... }

        string expected_tokens_as_string() { ... }
    }
