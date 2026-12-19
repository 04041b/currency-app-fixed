<template>
  <div
    class="currency-box"
    :class="{ active: active }"
    @click="changeActiveCoin"
  >
    <div class="container">
      <div class="flag-block">
        <svg-icon
          class="flag"
          :style="{ height: coin.type === 'crypto' ? '32px' : '' }"
          :iconClass="
            coin.type === 'crypto'
              ? coin.symbol.toLowerCase()
              : coin.countryCode.toLowerCase()
          "
        ></svg-icon>
        <span class="symbol">{{ coin.symbol }}</span>
      </div>
      <div class="input-block">
        <input
          ref="numberInput"
          type="text"
          inputmode="decimal"
          autocomplete="off"
          autocorrect="off"
          spellcheck="false"
          :placeholder="placeholderNumber"
          :value="active ? fromString : number"
          @input="updateFromString"
          @compositionend="updateFromString"
        />
        <div class="coin-name" ref="coinName">
          <span class="name">{{ coinName }}</span>
          <span class="sign">{{ coin.sign }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { mapState, mapGetters } from "vuex";

// Reduce any text to a plain non-negative number string (integer or decimal):
// digits and at most one decimal point. A comma is read as the decimal point
// (many mobile keypads only offer ",") unless the text already has a "." in
// it, in which case commas are thousands separators and are dropped.
function sanitizeNumber(text) {
  let s = String(text)
    .replace(/[０-９]/g, (d) =>
      String.fromCharCode(d.charCodeAt(0) - 0xfee0)
    )
    .replace(/[．。]/g, ".")
    .replace(/，/g, ",");
  s = s.includes(".") ? s.replace(/,/g, "") : s.replace(/,/g, ".");
  s = s.replace(/[^\d.]/g, "");
  const dot = s.indexOf(".");
  if (dot !== -1) {
    s = s.slice(0, dot + 1) + s.slice(dot + 1).replace(/\./g, "");
  }
  if (s.startsWith(".")) s = "0" + s;
  return s.replace(/^0+(?=\d)/, "");
}

export default {
  name: "CoinBox",
  props: {
    coin: Object,
  },
  data() {
    return {
      fromString: "", // 输入的需要转换到其他货币的数字字符串
    };
  },
  computed: {
    ...mapState(["activeCoin", "fromNumber", "appSettings"]),
    ...mapGetters(["getCoinBySymbol"]),
    active() {
      return this.activeCoin === this.coin.symbol;
    },
    number() {
      if (this.fromNumber === null) {
        return null;
      } else {
        let num = this.fromNumber * this.coin.rate;
        return this.active
          ? this.formatNumber(num)
          : this.formatNumber(num).toLocaleString();
      }
    },
    placeholderNumber() {
      if (this.active) {
        return 100;
      }
      let num =
        (100 / this.getCoinBySymbol(this.activeCoin).rate) * this.coin.rate;
      return this.coin.type === "crypto"
        ? this.formatNumber(num)
        : this.formatNumber(num.toFixed(2));
    },
    coinName() {
      return this.appSettings.lang === "cn" && this.coin.nameCN !== ""
        ? this.coin.nameCN
        : this.coin.name;
    },
  },
  methods: {
    formatNumber(num) {
      if (Number.isInteger(num)) {
        return num;
      }
      if (String(num).length - (String(num).indexOf(".") + 1) > 8) {
        return num.toFixed(8);
      }
      return num;
    },
    updateFromString(e) {
      // Let an IME finish composing; compositionend calls this again.
      if (e.isComposing) return;

      const input = e.target;
      const raw = input.value;
      const value = sanitizeNumber(raw);
      if (value !== raw) {
        // Vue does not patch the value of a focused input, so fix it here
        // and keep the caret where the user was typing.
        const caret = input.selectionStart;
        input.value = value;
        if (caret !== null) {
          const pos = Math.min(
            value.length,
            Math.max(0, caret + value.length - raw.length)
          );
          input.setSelectionRange(pos, pos);
        }
      }
      this.fromString = value;

      const number = parseFloat(value);
      this.$store.commit(
        "changeFromNumber",
        Number.isNaN(number) ? null : number / this.coin.rate
      );
    },
    changeActiveCoin() {
      if (!this.active) {
        if (this.fromNumber !== null) {
          // Start from the raw number, not the locale-formatted text
          // ("1,234.56"), so further typing keeps the right value.
          this.fromString = String(
            this.formatNumber(this.fromNumber * this.coin.rate)
          );
        }
        this.$store.commit("changeActiveCoin", this.coin.symbol);

        this.$refs.coinName.focus();
        setTimeout(() => {
          this.$refs.numberInput.focus();
        }, 500);
      } else {
        this.$refs.numberInput.focus();
      }
    },
  },
  created() {
    if (this.coin.type === "crypto") {
      this.iconUrl = `/assets/images/cryptos/${this.coin.symbol.toLowerCase()}.svg`;
    } else {
      this.iconUrl = `/assets/images/flags/4x3/${this.coin.countryCode.toLowerCase()}.svg`;
    }
  },
};
</script>

<style lang="scss" scoped>
.container {
  height: 54px;
  display: flex;
  justify-content: space-between;
  padding: 12px 12px;
  color: var(--font-color);
}

.flag-block {
  display: flex;
  align-items: center;
  user-select: none;

  .flag {
    height: 28px;
    width: 38px;
    border-radius: 4px;
  }
  .symbol {
    font-weight: 600;
    font-size: 18px;
    margin: {
      left: 12px;
    }
  }
}
.input-block {
  display: flex;
  flex-direction: column;
  flex: 2;
  justify-content: center;

  input {
    font-family: "Barlow", sans-serif;
    color: var(--font-color);
    text-align: right;
    font-weight: 500;
    font-size: 22px;
    border: none;
    caret-color: var(--primary-color);
    background: transparent;
    cursor: default;
    padding: {
      left: 12px;
      right: 0;
    }
    &:focus {
      outline: none;
    }
    &::selection {
      background: var(--primary-color);
      color: #edf5fd;
    }
    &::placeholder {
      color: var(--placeholder-color);
    }
  }
  .coin-name {
    text-align: right;
    font-size: 12px;
    color: #808b96;
    user-select: none;
    .name {
      margin-left: 2px;
    }
    .sign {
      margin-left: 2px;
    }
  }
}

.active {
  background: var(--primary-bg-color);
  border-radius: 12px;
  margin: 0px 6px;
  transition: margin 0.4s;
  input {
    color: var(--primary-color);
  }
}
</style>
